# 水井棋围线对战 · 抖音兴趣卡开源复盘

一张从零做到上线的**抖音兴趣卡（个人页作品）**完整复盘：把童年「水井棋 / 围线棋」做成青墨鎏金风的竖屏小游戏，含 3 种对战模式、9 关闯关、原创 Q 版角色「小井鱼」，并把这一路踩过的坑沉淀成 **5 个可复用 AI Skills**。

- 作品名：**水井棋围线对战**（卡面标题「围线水井棋」，简介：点子连线围线棋益智小游戏，支持 AI 对战、双人对战和九关闯关，围住格子得分）
- 形态：抖音个人页作品（兴趣卡 + 落地页一体）
- 线上分享页：https://www.iesdouyin.com/share/microapp/?token=ODUwRDhCRkI0QkU4NzZqdm80cWJp&share_channel=copy
- 玩法：在点阵上轮流连边（横/竖），围住一个方格就得分，围得多者胜；人机 / 双人棋盘 5×3（竖屏显示 3 列 × 5 行），闯关 1×1 → 5×4 共 9 关

## 目录导航

| 路径 | 内容 |
| --- | --- |
| [docs/PROJECT_RETRO.md](docs/PROJECT_RETRO.md) | 项目复盘：玩法、演进时间线、决策记录、15 条踩坑清单、难度实测数据、后续 TODO |
| [docs/LAYOUT_NOTES.md](docs/LAYOUT_NOTES.md) | 竖屏布局手册：竖盘转置、棋盘自适应公式、flex 约束、宿主安全区动态测量、结算浮层与点击热区 |
| [docs/AI_PLAYTEST_BEFORE_PUBLISH.md](docs/AI_PLAYTEST_BEFORE_PUBLISH.md) | **发布前最后一关：让 AI 自己玩一遍再发布**的门禁经验、9 关实测记录与坑 |
| [skills/](skills/README.md) | 5 个可复用 AI Skills（SKILL.md），可直接丢给任意 coding agent 使用 |
| [project/](project/README.md) | 产物：DESIGN.md 设计规范、feed 配置、核心源码与结构说明 |

## 可复用 AI Skills

| Skill | 一句话用途 |
| --- | --- |
| [`interest-card-playtest-gate`](skills/interest-card-ai-playtest-gate/SKILL.md) | **发布前让 AI 自己逐关实打通关**：提示/悔棋通关、逐关截图、按钮点通、控制台零报错再 precheck/publish |
| [`interest-card-portrait-layout`](skills/interest-card-portrait-layout/SKILL.md) | 兴趣卡竖屏小游戏三模式布局：竖盘、自适应棋盘、上下留白对称、安全区、超瘦高棋盘点击陷阱 |
| [`interest-card-level-design`](skills/interest-card-level-design/SKILL.md) | 关卡与 AI 难度曲线：尺寸递进排关、困难只放人机、9 关同步清单、逐关可通关验收 |
| [`interest-card-character-ip`](skills/interest-card-character-ip/SKILL.md) | 卡通角色版权自查 + 「同画风结构变种」改形象流程（不从零生成、不只换色） |
| [`interest-card-release-ops`](skills/interest-card-release-ops/SKILL.md) | 校验 → 实测 → 预检 → 发布全流程速查，含平台沙盒 503/504/会话超时的排查顺序 |

安装方式：把 `skills/<name>/SKILL.md` 复制到你的 agent skills 目录（例如 `~/.doubao/agent_mode/workspace/.skills/<name>/SKILL.md` 或项目内 `.agents/skills/<name>/SKILL.md`），agent 会按 frontmatter 的 description 自动触发。

## 角色与素材（小井鱼）

> 角色版权审查结论：早期直接使用的开源「大肥鱼」是 OC「溟月」二创（CC BY-NC-SA 4.0，禁商用、衍生需同协议），**不能用于公开发布的兴趣卡**。最终角色「小井鱼」在保留可爱画风的基础上做结构性重构：青碧色齐耳短发 + 侧麻花辫、金色发带 + 小鱼发夹、青墨绿国风立领短袄 + 米白百褶裙（裙摆金色 2×2 水井棋盘纹），去掉女仆装 / 鲸鱼鳍耳 / 鲸鱼尾。详见 [skills/interest-card-character-ip](skills/interest-card-character-ip/SKILL.md)。

| 素材 | 说明 | 链接 |
| --- | --- | --- |
| 小井鱼 · 正面立绘 | 384×512 透明 PNG | https://lf-aihub.douyinpic.com/obj/developer/card_7724300138918906675_ext/4c77574b2ba9.png |
| 小井鱼 · 侧身思考 | 304×512 透明 PNG | https://lf-aihub.douyinpic.com/obj/developer/card_7724300138918906675_ext/27778df9959a.png |
| 卡片上方背景图 | 1440×2560 青墨山水 + 金线棋盘 + 小井鱼 | https://lf-aihub.douyinpic.com/obj/developer/card_7724300138918906675_ext/64443dade053.png |
| 应用图标 | 512×512 | https://lf-aihub.douyinpic.com/obj/developer/card_7724300138918906675_ext/c552ce7d8627.png |
| 封面 | 1080×1920「围线棋」徽标 | https://lf-aihub.douyinpic.com/obj/developer/card_7724300138918906675_ext/imagex-q75/e5e79fe7ffc4.png |
| 背景音乐 | 自制 50s 欢快国风电子纯音乐 | https://lf-aihub.douyinpic.com/obj/developer/card_7724300138918906675_ext/b61852ed7b84.m4a |

## 截图

运行截图（人机/双人/闯关/结算/关卡选择）保存在原工程的 `.dycard/artifacts/browser/default/`（如 `v8-lv1-win.png` … `v8-lv9-win.png`、`v8-levels.png`、`v8-final-ai.png`），未随仓库分发，可按 [docs/PROJECT_RETRO.md](docs/PROJECT_RETRO.md) 的「复现」一节重新截取。

## 许可与声明

- 本仓库的文档、Skill 文本与示例代码采用 **MIT** 许可；欢迎学习、修改、二次分发并保留出处。
- 角色「小井鱼」的立绘与背景图是为本项目原创重构的设计，图片托管在平台 CDN，仅作本项目展示；**不要**将原开源「大肥鱼」素材或其二次改色版用于公开作品或商业用途。
- 抖音、抖音兴趣卡相关名称与平台素材版权归其权利人所有。
