# 复盘：矩阵改版 yitang 一堂第一期自学页——盲区文件漏扫 + 短 SHA 推 ref 失败（2026-11-28）

> 事件：把 chai 第一期工作坊全量素材（落地页/手册/11 张打印卡/课件/PDF）改写成一堂双三角口径，上线 yitang.aibay.asia/workshop/first/。3 个 worker 并行改写 + 1 个 verifier + 我推送。线上验收通过，但过程中暴露两个可复用的坑：**没派给 worker 的文件成了禁词盲区**、**refs 端点只收 40 位 SHA**。

## 1. 门（GATE — 事件与影响）

- 发生了什么：
  1. 矩阵分工：W1 落地页+手册、W2 11 张 handouts、W3 课件+首页入口+导航。verifier 扫 /tmp/yt-out 全树：禁词 FAIL 2 处（都在我自己拉的 `dist/index.html`），链接断 3 处，构建 PASS。
  2. 修完推送 `dc915862`，Actions 成功。线上 bundle 验收：首页 bundle **「拆」字残留 5 处**——来自 `src/pages/About.jsx`（关于页）和 `src/components/YitangFooter.jsx`（页脚「姊妹站：小蛮腰·拆AI」）。这两个文件不在任何 worker 的产出范围，verifier 只扫 /tmp/yt-out，扫不到。
  3. 补丁 `461e2413` 清掉后二次验收：bundle 拆 0 / 小蛮腰 0 / 心光 0，11 个静态页全 0。
  4. 推送过程中：首次 PATCH `/git/refs/heads/main` 传了 8 位短 SHA → 422 `At least 40 characters are required`。回读断言也误报一次（用了页面上不存在的关键词，且把字符数当字节数）——脚本按设计中止，ref 未动，无线上影响。
- 影响：首次上线到补丁上线之间约 5 分钟，首页关于页/页脚带 chai 场域词；主流程无事故。矩阵 4 个 agent 总耗时约 25 分钟。
- 怎么发现的：线上 bundle `grep -o '.\{60\}拆.\{60\}'` 定位到两处上下文，再反查 import 图（App 只引 Yitang 版 Navbar/Footer，残留来自 About + YitangFooter）。

## 2. 成（SUCCESS — 哪些机制起了作用）

- **「提交后先回读再动 ref」守则**（上篇复盘立的）在本次误报时救了一次：断言失败 → ref 不动 → 我排查发现是断言自己写错，仓库文件其实字节级正确。守则的价值是「宁可多一轮核对，不让坏提交上 main」。
- **SPA 验收 grep bundle 而非 HTML**：HTML 看不出「拆」字，bundle 一眼定位。
- **Verifier 跑本地 vite build**：提前发现 jsx 可编译，避免 Actions 失败一轮。
- **W1 自主发现 raw 下载的 guide.html 被截断**（19KB 无 `</body>`），改用线上完整版，避免手册后半截丢。
- 本次无——缺「禁词扫描范围 = 线上 bundle 而非产出目录」和「refs 端点完整 SHA」两条守则，进 ACTION。

## 3. 行（ACTION — 行动项）

| # | 行动项 | 文件路径 | Owner | 完成判据（可度量） |
|---|---|---|---|---|
| 1 | site-deploy-playbook 第七节补两条：① 禁词/场域词验收必须扫**线上 bundle**（`assets/index-*.js`），不只扫产出目录——没派给 worker 的既有文件（About/Footer/旧 Navbar）是盲区；② `PATCH /git/refs/*` 的 sha 字段必须 40 位完整，`GET /commits/{sha}` 取 | `docs/playbooks/site-deploy-playbook.md` | 本会话 | 第七节含「扫线上 bundle」「40 位」字样 |
| 2 | 回读断言的关键词必须先在本地文件 grep 确认存在，且比对字节数（`len(bytes)`）不比字符数 | `docs/playbooks/site-deploy-playbook.md`（同节） | 本会话 | 同节含「关键词先本地验证」 |
| 3 | PROJECT-OVERVIEW 索引补本篇行 | `docs/PROJECT-OVERVIEW.md` | 本会话 | 索引含 `2026-11-28-yitang-first-workshop-matrix.md` |

## 4. 闭环（LOOP — 反馈回写）

- [x] 行动项引用的素材文件已实际更新：site-deploy-playbook 第七节追加；
- [x] 更新内容已在本复盘记录；
- [x] PROJECT-OVERVIEW 文档索引已补本篇行；
- [ ] 非内容打回类复盘，第四项不适用。

## 5. 无指责（SAFE — 归因）

- 盲区归因于**分工设计**而非 worker：verifier 的扫描范围定义成了「产出目录」，没人负责「站上既有但未改的文件」。多 worker 并行时「不变文件」也是发布面的一部分。
- 短 SHA 失败归因于 API 契约不一致：tree/commit 端点接受短 SHA，refs 端点不接受；此前两次推送传的是完整 SHA 所以没踩到。
- 回读误报归因于断言写法（关键词没先在本地验证），守则本身是对的。

---

## 附：矩阵分工模板（下次复用）

| 角色 | 范围 | 关键约束 |
|---|---|---|
| W1 | 落地页 + 手册 | 禁词表 + 替换表 + 区块不删 + 链接规则 |
| W2 | 打印材料全套 | 文件名也查禁词；RIA→双三角四步改写全文单独审 |
| W3 | 课件/海报/首页入口/导航 | `<a href>` 不是 `<Link to>`（静态页不经 Router） |
| Verifier | **全树禁词 + 断链 + 本地 build + 内容完整性抽查** | 只读，不修 |
| 我 | HEAD 审计 → blobs(二进制 base64) / content(文本 UTF-8) → tree(base_tree=main) → commit → **回读** → ref(40 位) → Actions → **线上 bundle grep** | — |
