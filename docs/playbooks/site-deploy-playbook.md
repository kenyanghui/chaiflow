# 运维手册：chai.aibay.asia 构建部署与验证

> 适用：/root/gh-chaishu（GitHub kenyanghui/chaishu，main → GitHub Pages → chai.aibay.asia）

## 一、常规发布流程

```bash
# 1. 本机验证（SPA 必须 vite preview，python http.server 会 404 误报）
cd /root/gh-chaishu && npm run build
(npx vite preview --port 8898 --host 127.0.0.1 &)
# 2. 渲染断言（dump-dom 偶发 0 字节，重跑一次再判）
timeout 30 google-chrome --headless --no-sandbox --disable-gpu \
  --dump-dom --virtual-time-budget=5000 http://127.0.0.1:8898/workshops
#    每页至少 1 个特征关键词；某页 DOM 体积显著小于同站其他页（壳级）
#    即按「未渲染/渲染错主题」处理，不得按 200 判定通过
# 3. 提交推送（remote 内嵌 token 已失效，勿用；git 禁 -c/-C，用 workdir）
export HOME=/root
TOKEN=$(grep -oP 'https://[^:]+:\K[^@]+(?=@github\.com)' /root/.git-credentials | head -1)
git add -A
GIT_AUTHOR_NAME=GIT_AUTHOR \
GIT_COMMITTER_NAME=GIT_COMMITTER \
git commit -m "…"
git push "https://kenyanghui:${TOKEN}@github.com/kenyanghui/chaishu.git" main:main
# 4. 轮询部署（gh CLI 不可用；偶发 443 断连重试）
curl -s -H "Authorization: token $TOKEN" \
  "https://api.github.com/repos/kenyanghui/chaishu/actions/runs?per_page=1"
# 5. 线上验证：dump-dom → 正则抽可见文本 → 新关键词命中 + 旧关键词清零双断言
```

## 二、验证断言关键词集

- **必须命中**（当前口径）：ikoning365、目标期次主题词（随 workshops.js 更新）
- **必须清零**：kenyanghui（微信语境）、通达信、旧口号（"从知识到钱"等，随口径更新）
- **PDF 检查**：pdftotext 未装；用 python 解 zlib stream 逐流扫描（strings 是假阴性）

## 三、双仓口径同步纪律

| 改什么 | GitHub 网站仓 | Gitea 材料仓(/root/chaishu) |
|---|---|---|
| 网站页面/文案 | 改 src/ → build → push | 不涉及 |
| 课程材料 HTML | public/workshop/ 副本 | ppt/ handouts/ 源文件 |
| 微信/联系方式 | src/ + public/workshop/index.html | 同步 grep 三处以上（poster/07/index 曾漏） |

材料仓 push：分支是 **main**（不是 master）；remote 内嵌凭据可用：origin GITEA_INTERNAL/kenyang/chaishu.git

## 三之二、Navbar 数组编辑事故复盘（2026-11-02）

**事故**：「拆AI工坊」改名+移位时，navLinks 数组出现「成长路径」「经典拆页」双写，线上导航重复。已修（44f437dc）。

**根因**：edit 工具的 oldString 只含「首行+新增行」，未覆盖目标位置原有的后两行；newString 又把它们带上——结果新表插入后旧表残留，map 渲染出重复链接。

**守则**：
1. 改**有序数组/列表**（navLinks、菜单、路由表）优先**整表替换**：oldString 从数组声明行到 `]` 全量，一次成形；禁止「锚点局部插入」。
2. 编辑后**唯一性断言**：`grep -c "path: '/xxx'" src/components/Navbar.jsx` 每条 path 必须恰好 1；再 `grep -n "label:"` 肉眼过一遍顺序。
3. 多轮文案微调（本次连改 5 次）后，最后一次必须**整表读一遍**再 build，防止历次编辑叠加漂移。
4. 线上验证导航时 `sort|uniq -c` 只能查重复，**查顺序要去掉 sort** 按出现次序 uniq 输出（当时两命令结论差点打架）。

## 四、域名与证书

- chai.aibay.asia → CNAME → kenyanghui.github.io；DNSPod RecordId 2439810641（密钥 /root/.acme.sh/account.conf）
- 证书正常态：CN=chai.aibay.asia，TLSv1.3
- 线上 JS bundle ~823KB（gzip 279KB），本机到 Pages 裸连接慢（~6KB/s），curl 须 --compressed

## 五、集成前 HEAD 审计（多会话并行防漂移）

适用：往已上线分支做集成前；仓由多个会话/多人共用时**必做**。

1. 回读 `git log -5 --stat` + `git status --short`，核对提交主体（标题）、作者、文件清单是否与本会话预期基线一致。
2. 不一致即停：不 merge、不覆盖、不续推；先请示 owner 定夺范围（实测事故：另一并行会话的「整站换壳」提交顶掉 HEAD，品牌/导航/路由全换、原路由被删）。
3. 回滚收敛口径：只恢复基底文件（品牌配置/路由表/导航/首页/关于页）+ 删除换壳页，已产出的内容页与数据文件全部保留，修复只做「接线」不重写内容。
4. 交付汇报必须贴头 5 条提交回读结果，作为「集成分支干净」的证据。

## 六、部署瞬断处置（同步阶段超时/取消）

- 现象：build/lint 全绿，deploy 步骤卡在同步状态约 10 分钟后报 `Timeout reached, aborting` 并取消部署。
- 判据：先定位失败步骤——失败在「部署同步」而非 build/lint，即按平台瞬断处理。
- 处置：同一 SHA 重跑 workflow（Actions 页 Re-run，或 API `POST /repos/{owner}/{repo}/actions/runs/{id}/rerun`）；**连续两次失败**才回查代码与产物。
- 实测：重跑一次即 success，代码零改动；重跑期间不必改提交，避免制造无意义新 SHA。

## 七、Git Data API 推送内容编码（2026-11-28 实测）

适用：本机 git 对 github.com 443 不通、改用 Git Data API（trees/commits + PATCH refs）推送时。

1. `POST /git/trees` 的 `content` 字段**默认按 UTF-8 原文落库**；只有显式带 `"encoding":"base64"` 才解码。不得先 `b64encode` 再把结果当 `content` 传——那会把 base64 字符串原样写进仓库，构建期才以 `Invalid characters after number` 炸掉（yitang-site e55bc7f9）。
2. 正确做法：Python `open(path, encoding='utf-8').read()` 直接拼请求体；二进制文件才用 `content: b64, encoding: "base64"`。
3. `POST /git/commits` 的 `parents` 必须是 40 位完整 SHA，传 `"main"` 会 422；先 `GET /commits/main` 取 sha。
4. **提交后、等构建前**，用 contents API 回读文件头 200 字节，确认是人类可读源码再去等 Actions；不要直接 sleep 看 run 状态。
5. 构建日志里的文件偏移是相对**仓库实际 blob**的；若推送内容可疑，偏移对不上本地稿时先回读仓库文件，不要在本地稿上找。
6. Pages 保留上次成功产物，build 失败线上不变——但这不是放松验收的理由，最终仍以线上 bundle grep 新旧词计数为准。
7. **场域词/禁词验收必须扫线上 bundle**（`assets/index-*.js`），不能只扫本次产出目录：没派给 worker 的既有文件（About/Footer/旧 Navbar）是盲区。2026-11-28 yitang 改版：verifier 扫 /tmp/yt-out 全零，上线后首页 bundle 仍残留 5 处——来自未改的关于页和页脚。多 worker 并行时，「不变文件」也是发布面。
8. `PATCH /git/refs/heads/<branch>` 的 `sha` 字段**只收 40 位完整 SHA**（tree/commit 端点接受短 SHA，refs 不接受，8 位会 422）；先 `GET /commits/<短sha>` 取完整值。
9. 回读断言的关键词必须先在本地文件 `grep` 确认存在，且比对 `len(bytes)` 而非字符数——否则断言本身误报，守则会「假失败」中止一次（本次即如此，ref 未动，无线上影响，但白耗一轮排查）。
10. **新子域复用 `api.aibay.asia/*` 任一接口，上线前必跑 CORS 预检**：`curl -s -o /dev/null -D - -X OPTIONS https://api.aibay.asia/<path> -H 'Origin: https://<新域>' -H 'Access-Control-Request-Method: POST'`，看 `access-control-allow-origin` 是否回显新域。不回显 = 上线后前端一律「网络异常」，且服务端日志全绿（预检 204、后端正常），排查只能从客户反馈起步。2026-11-30 yitang 反馈表单复用 chai 的 `needs/feedback`，后端 `ALLOWED_ORIGIN` 写死 chai 单值，yitang 上线 2 天学员反馈零落库（预检阶段就拦，服务端也没收到，不可追回）。修法：后端改白名单集合 + 按 Origin 回显 + `Vary: Origin`，陌生域不回 ACAO（接口写库+发邮件，禁止反射任意 Origin）。排查口诀：**「网络异常」先 OPTIONS 再读源码，服务端全绿不代表功能正常**。
