# 产物目录（project/）

本目录是「水井棋围线对战」的可公开产物：配置、核心规范摘录与代码要点。完整工程（`src/`、`opencard/`、`closed-domain-server/` 等）在原创作者工程中，本文给出结构与关键实现位置，方便对照学习。

## 文件清单

- [DESIGN_SUMMARY.md](DESIGN_SUMMARY.md) —— DESIGN.md 核心：视觉方向、设计 Token、卡面/落地页结构、动效与台词机制（完整版 24KB 见原工程 DESIGN.md）
- [feed-card.json](feed-card.json) —— 信息流卡片发布配置（背景图、BGM、按钮、标题前后缀、主色、分享页链接）
- [card-routing.json](card-routing.json) —— 个人页作品路由配置（`cardType: post`，`server_deploy_mode: none`）

## 原工程结构与关键位置

```
水井棋围线对战/
├─ DESIGN.md                      设计规范（视觉方向 / Token / 卡面 / 落地页 / 动效 / 台词）
├─ feed/feed-card.json            卡片发布配置（见本项目同名文件）
├─ config/card-routing.json       作品形态与部署
├─ src/                           落地页（Taro + React）
│  ├─ pages/index/index.tsx       三模式主页面（973 行）：状态、布局公式、棋盘渲染、AI 调度、结算浮层、选关
│  ├─ app.css                     样式（1306 行）：青墨鎏金主题、棋盘自适应、安全区、浮层动画
│  ├─ lib/wellchess.ts            核心玩法（511 行）：棋盘/落子/围格计分、LEVELS 9 关、AI 走法（easy/medium/hard）
│  ├─ lib/custom-nav-layout.ts    宿主安全区动态测量（4 级降级）
│  ├─ lib/sfx.ts                  WebAudio 合成音效 + 震动降级
│  ├─ components/custom-nav-space.tsx  顶部安全区占位组件
│  └─ hooks/use-custom-nav-layout.ts
├─ opencard/                      卡片（卡面）
│  └─ src/pages/index/index.tsx   卡面：比分条 + 小井鱼气泡 + 2×2 迷你盘 + 「开始闯关」按钮
└─ .artifacts/                    角色立绘、背景、封面、布局草图、浏览器验收截图
```

## 需要原样引用的核心公式与配置

- 竖盘与棋盘公式、CSS 约束、安全区 4 级降级：见 [`../docs/LAYOUT_NOTES.md`](../docs/LAYOUT_NOTES.md)
- 9 关配置表与难度结论：见 [`../docs/PROJECT_RETRO.md`](../docs/PROJECT_RETRO.md) §2、§6
- 角色替换与版权审查：见 [`../skills/interest-card-character-ip/SKILL.md`](../skills/interest-card-character-ip/SKILL.md)
- 发布与沙盒排查：见 [`../skills/interest-card-release-ops/SKILL.md`](../skills/interest-card-release-ops/SKILL.md)
