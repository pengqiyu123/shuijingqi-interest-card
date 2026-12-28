---
name: interest-card-release-ops
description: 抖音兴趣卡改完代码后的校验、截图验收、预检、发布与平台沙盒故障排查时使用。当要 push/verify/浏览器截图/precheck/publish，或遇到沙盒繁忙 503/504/RPC 超时、首发确认链接、发布资料同步时触发。
---

# 兴趣卡发布流程与沙盒故障处置

## 0. 标准顺序（改完代码后）

1. `interest-card-cli status --json` 看登录/冲突；`dev status --json` 看开发服务（`ready:false` 时 `dev restart --json`，等三端口 Listening）
2. `push --message "<≤16字中文摘要>" --caller-agent=doubao --json`，确认 `ok:true`
3. `verify --json` 全绿（完整校验加 `--full`）；失败按 `error.details.stdout/stderr` 改代码 → push → 重跑；禁止跳过、禁止改 `scripts/`
4. `browser open/shot/act/run` 截图验收 + `browser read console --level error`；必须用真实 `artifacts[].path` 打开看图
5. `publish config --json` 回读四件套：`appName`、`summary`、`appIcon`+搜索词、`coverUrl`；缺/占位立即补
6. `coverEditable:true`（未首发 / 原作品被删）才做封面：`cover inspect-candidate` 看图 → `cover save`；已发布（false）封面锁定，禁止重做
7. `precheck --json` → `publish check` → `publish submit --json`
8. 首发返回 `awaiting_confirmation`：把 `data.userMessage` / `data.confirmUrl` **原样**发给用户点「确认发布」；之后二次编辑才纯终端直发

## 1. 常见报错与处置

| 报错 | 含义 | 处理 |
| --- | --- | --- |
| `CARD_SANDBOX_ERROR` / RPC `GetSessionInfo` timeout | 平台沙箱服务超时 | 不是代码/账号问题；等 30–60s；`dev status` → `dev restart` → 重试 verify |
| `HTTP_ERROR 503 upstream connect error / connection termination`（sandbox/output） | 平台网关或沙箱繁忙 | 等一两分钟重跑；连续失败 3 次就停下告知用户平台侧故障 |
| `HTTP_ERROR 504 Gateway Time-out`（sandbox/exec 或 sandbox/output，volc-dcdn） | 网关超时，长请求被截断 | 同上；先 `dev restart`，再重试/拆分长任务 |
| `CARD_AUTH_EXPIRED` / 要求登录 | 登录过期 | `login --platform creator --json`，按返回 userMessage 原样发用户 |
| `CARD_PRECHECK_DIRTY_SANDBOX` | 沙箱有未提交改动 | 本地核对后 push 再重跑 precheck |
| `CARD_COVER_LOCKED_AFTER_PUBLISH` | 已发布封面锁定 | 不要重做封面，直接二次编辑提交 |
| `CARD_VERSION_IN_FLIGHT` | 有版本在审 | 等审核，不要重复提交 |

> **关键判断**：`status` 返回 `loggedIn: true` 而报错是沙盒 RPC / HTTP 时，退出重登无效；也不要在本地另起预览，更不要拿自己的云电脑替代——构建、预览、校验、预检、发布都必须在平台沙盒里跑。

## 2. 实测通关（browser）

- 多步操作写进 `steps.json` 用 `browser run --steps` 批量跑；自动点击约 10 秒/步，一关 3–5 分钟；可开多个子代理但沙箱浏览器串行，别互相踩。
- 过关可用「提示」按推荐落子，卡住可「悔棋」/重开；每关结算截图留证（命名如 `v7-lv1-win.png`）。
- 极端关卡（如 2×1 竖摆 1×2）必须真的点一次「返回」「选关」确认可点。
- 收尾：`browser close`，清 `.tmp/`，`open --print-only --json` 拿链接交付。

## 3. 改版后的资料同步

- summary 写关数（「九关闯关」不能留「十关」）；appName ≤ 20 字；搜索别名/标签齐全。
- 改关卡 / 改角色时：`feed-card.json` 背景 URL、封面、DESIGN.md、文案一起改，再重新 precheck。

## 4. 严禁

- 不跑 `pnpm install / pnpm add / pnpm dev / npm run dev / pnpm verify`；不新建或修改 `scripts/` 下的打包/校验脚本。
- 不手改 `.dycard/` 下文件；不写本地路径或 `data:` URL；凭证不入代码/日志/回复。
- 不跳过 `publish submit` 的首发确认步骤。
