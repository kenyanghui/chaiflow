# 复盘：yitang 反馈「网络异常」——共用后端 CORS 白名单漏新域（2026-11-30）

> 事件：yitang.aibay.asia/workshop/first/ 的课程反馈表单，学员点提交一律
> 报「网络异常，请稍后再试」。根因不是网络——反馈接口是 chai 的
> `needs-backend`（道虾 :8193），yitang 复用它时 CORS 白名单只写死了
> `chai.aibay.asia`，浏览器预检拿不到匹配的 origin 就拒绝读响应。
> 从 11-28 yitang 上线到 11-30 修复，学员反馈**零落库**。

## 1. 门（GATE — 事件与影响）

- 发生了什么：
  1. yitang 自学页把 chai 第一期的落地页整页改写复用，反馈表单的
     `fetch("https://api.aibay.asia/needs/feedback")` 原样带过来了。
  2. 后端 `app.py:19` 是单值 `ALLOWED_ORIGIN = "https://chai.aibay.asia"`，
     `_cors()` 不管请求 Origin 是什么都回这一个。yitang 页面发请求时
     预检 `Access-Control-Allow-Origin` 与页面 origin 不匹配 → 浏览器
     拦截响应 → 前端 `.catch` → 「网络异常」。
  3. 11-30 17:04 客户反馈后排查：`curl -X OPTIONS` 带三种 Origin 对照，
     全部回同一个 ACAO，一眼定死是写死白名单而非反射。库查证：
     `feedback` 表 4 条全是 11 月初 chai 的，**yitang 来源 0 条**。
  4. 改为 `ALLOWED_ORIGINS = {chai, yitang}` 集合 + 按 Origin 回显 +
     `Vary: Origin`，陌生域仍不回 ACAO；`py_compile` 过再 restart；
     预检 yitang 回显 ✓ / 陌生域无 ACAO ✓ / chai 回归 ✓ / 真实 POST
     `200 {"ok":true,"mailed":true}` ✓；探针行已删。
- 影响：yitang 上线 2 天内全部学员反馈丢失（预检阶段就拦了，服务端也没收到，
  不可追回）；chai 侧不受影响。
- 怎么发现的：**客户口头反馈**——没有任何监控/告警。服务端日志看不到异常
  （预检 204 一切正常），后端视角「一切健康」，这正是 CORS 故障的隐蔽性。

## 2. 成（SUCCESS — 哪些机制起了作用）

- **先 OPTIONS 对照再读源码**：预检用 yitang / 陌生域 / chai 三个 Origin
  并排打，返回同一个 ACAO → 立刻排除「反射型配置错」和「nginx 加头」两种
  可能，直接定位到应用层写死常量，5 分钟定根因。
- **后端活着 ≠ 功能正常**：直接 POST 返 400 业务校验、TLS 正常、IP 可达，
  这组「全绿」反而证明了问题不在服务端而在浏览器策略层——没有在这上面
  绕弯路去查服务端。
- **改生产前备份 + py_compile + 不放开**：`app.py.bak-cors-*`、编译校验
  过再重启、白名单而非反射（接口会写库+发邮件，反射等于任何人可跨域打）。
- **验证探针自己清**：POST 验证触发了真实邮件 `mailed:true`，验证完
  立刻删探针行，库回到原 4 条，没把 debug 数据留在正式反馈里。
- 本次无——缺「新域复用既有 API 必须登记 CORS」守则，进 ACTION。

## 3. 行（ACTION — 行动项）

| # | 行动项 | 文件路径 | Owner | 完成判据（可度量） |
|---|---|---|---|---|
| 1 | site-deploy-playbook 第七节追加第 10 条「新子域复用 `api.aibay.asia/*` 任一接口，上线前必跑 CORS 预检」：OPTIONS 命令 + 不回显的症状 + 修法 + 排查口诀 | `docs/playbooks/site-deploy-playbook.md` | 本会话 | 第七节含第 10 条且带 `curl -X OPTIONS` 命令 |
| 2 | needs-backend 白名单改为集合（已做）；后续新域接入只改 `ALLOWED_ORIGINS` 一行，不动 `_cors()` 逻辑 | 道虾 `/root/needs-backend/app.py:19` | 本会话（已完成） | 预检 yitang/chai 回显、陌生域无 ACAO |
| 3 | README 决策表补 D29 行 | `README.md` | 本会话 | 表含 `\| D29 \|` 行 |
| 4 | PROJECT-OVERVIEW 索引补本篇行 | `docs/PROJECT-OVERVIEW.md` | 本会话 | 索引含 `2026-11-30-yitang-feedback-cors.md` |

## 4. 闭环（LOOP — 反馈回写）

- [x] 行动项 1 已写：site-deploy-playbook 第七节第 10 条（文件存在，D28 并入的是 site-iteration-playbook，两者并存）；
- [x] 行动项 2 已在生产生效并验证；
- [x] README D29 行、PROJECT-OVERVIEW 索引行已补（随本篇同 commit 推送）；
- [x] 更新内容已在本复盘记录。

## 5. 无指责（SAFE — 归因）

- 根因归因于**接口复用缺少登记面**：`needs-backend` 是 chai 为单一站点写的，
  CORS 单值在那个语境下是正确的。yitang 复用时没有一张「谁在用这个 API」
  的清单，也没有「复用 API 要检查什么」的清单，漏加是流程空白的必然结果，
  不是改页面的人粗心。
- 「网络异常」文案归因于前端错误处理把所有 fetch 失败归一成一句——
  它掩盖了 CORS 这个具体原因，让排查只能从客户端反馈起步。

---

## 自检表

| # | 检查项 | 通过 |
|---|---|---|
| 1 | 行动项 ≤5 条 | ☑ (4) |
| 2 | 每条行动项有具体文件路径 | ☑ |
| 3 | 每条行动项可度量 | ☑ |
| 4 | 无「下次小心」式空话 | ☑ |
| 5 | 无个人指责，归因于流程/工具/信息 | ☑ |
| 6 | LOOP 段 checkbox 已勾或注明未完成原因 | ☑ |
