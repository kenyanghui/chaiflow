# 复盘：Git Data API 推送文件内容误按 base64 入库，Pages 构建失败一轮（2026-11-28）

> 事件：改 yitang.aibay.asia（kenyanghui/yitang-site）首页「三线出口」一条文案。本机 git 对 github.com 443 不通，按既有的 Git Data API 法推送。第一次提交把文件内容以 base64 字符串原文写入仓库，Actions 构建 `npm run build` 失败（`Invalid characters after number`），线上未变（旧产物仍在服务）；第二次提交改为 UTF-8 原文后构建成功、线上 bundle 验证到新文案。

## 1. 门（GATE — 事件与影响）

- 发生了什么：
  1. 从 raw.githubusercontent.com 拉下 `src/data/yitang.js`，本地改一行（`底座·LoongBuddy 系统线` → `建AI工作流`）。
  2. 提交时先 `base64.b64encode()` 得到字符串，塞进 Git Trees API 的 `content` 字段，但**没有同时声明 `"encoding": "base64"`。
  3. GitHub 的语义是：`content` 字段默认按 UTF-8 原文落库，只有显式 `encoding: "base64"` 才解码。于是仓库里出现了一个 2800 字节的纯 base64 文本「js 文件」。
  4. 推送后未先回读文件内容，而是直接等 90 秒看 Actions——run `46111482312` 构建失败。再去 raw 回读才看见文件开头是 `ZXhwb3J0IGNvbnN0IERVQUxf…`。
  5. 重新用 Python 直接读 UTF-8 原文构造请求体提交，构建成功（`fc9c5859`），线上 `assets/index-*.js` grep 到 `建AI工作流`，且旧词 0 命中。
- 影响：线上站点无感知（Pages 保留上一次成功产物，失败构建不替换）；多耗一轮构建约 3 分钟；仓库 main 多一个坏提交（e55bc7f9）留在历史里。
- 怎么发现的：Actions run 状态 `completed/failure` → 拉 job logs 定位到 `npm run build` 的 `Invalid characters after number - in src/data/yitang.js at 1239..1240`。注意：错误偏移 1239 落在 base64 文本里，若直接在**本地改好的文件**上找该偏移会一无所获（本次即如此绕了一圈），偏移是相对**仓库里那个坏文件**的。

## 2. 成（SUCCESS — 哪些机制起了作用）

- GitHub Pages 的「上次成功产物继续服务」机制：坏提交触发的构建在 `npm run build` 就挂了，`upload/ deploy` 步骤全部 skipped，线上零影响。
- 验收纪律「SPA 不能看 HTML，要 grep 线上 bundle」：最终判定以 `assets/index-*.js` 里新旧词计数为准，没有被 SPA 首屏骗过。
- 推送后顺手用 contents API 回读仓库文件（而不是只信 raw）确认了 `建AI工作流 in c == True / LoongBuddy in c == False`。
- 本次无——缺一条「Git Data API 提交后、等构建前，先回读文件头 200 字节确认是人类可读源码」的守则，进 ACTION。

## 3. 行（ACTION — 行动项）

| # | 行动项 | 文件路径 | Owner | 完成判据（可度量） |
|---|---|---|---|---|
| 1 | site-deploy-playbook 新增「七、Git Data API 推送内容编码」一节：`content` 字段默认 UTF-8 原文直传；二进制才用 `encoding:"base64"`；提交后必回读文件头 | `docs/playbooks/site-deploy-playbook.md` | 本会话 | 该节存在且含「不得先 b64encode 再当 content 传」字样 |
| 2 | 构建失败日志里的文件偏移，先对照**仓库实际 blob**再定位，不在本地稿上找 | `docs/playbooks/site-deploy-playbook.md`（同节） | 本会话 | 同节含「偏移相对仓库 blob」提示 |
| 3 | PROJECT-OVERVIEW 文档索引补本篇行 | `docs/PROJECT-OVERVIEW.md` | 本会话 | 索引含 `2026-11-28-git-data-api-base64.md` 一行 |

## 4. 闭环（LOOP — 反馈回写）

- [x] 行动项引用的素材文件已实际更新：site-deploy-playbook 新增第七节；
- [x] 更新内容已在本复盘记录（见上表 1、2）；
- [x] PROJECT-OVERVIEW 文档索引已补本篇行；
- [ ] 非内容打回类复盘，第四项不适用。

## 5. 无指责（SAFE — 归因）

- 问题归因于工具语义陷阱：`contents` API（GET）返回的是 base64，容易让人误以为 `git/trees` 的 `content` 也吃 base64；两个 API 对「编码」的默认值相反，且错误是静默落库、构建期才炸。
- 不涉及个人能力评价；此前 chaiAI 站用同法推送成功是因为那次直接传了原文，没有编码这一步，经验未被写成显式守则，本次补上。

---

## 附：正确写法（可直接复用）

```bash
# 文件内容用 Python 读 UTF-8 原文直接拼请求体，不要 b64encode
python3 - <<'EOF' > /tmp/tree-req.json
import json
content = open('/tmp/yitang-data.js', encoding='utf-8').read()
print(json.dumps({"base_tree":"main","tree":[
  {"path":"src/data/yitang.js","mode":"100644","type":"blob","content":content}]}))
EOF
TREESHA=$(curl -s -X POST -H "Authorization: token $TOKEN" \
  -H "Content-Type: application/json" -d @/tmp/tree-req.json \
  https://api.github.com/repos/OWNER/REPO/git/trees | python3 -c 'import json,sys;print(json.load(sys.stdin)["sha"])')
# parents 必须是 40 位完整 SHA（本次第一轮还踩了 parents:"main" 被 422 的坑，要先用 /commits/main 取完整 sha）
# 提交后立刻回读头 200 字节，是人类可读源码再去等 Actions
```
