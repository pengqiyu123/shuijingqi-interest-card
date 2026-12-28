# 可复用 AI Skills（5 个）

这些 Skill 提炼自「水井棋围线对战」项目实战，适用于给抖音兴趣卡 / 竖屏小游戏做开发的 coding agent。每个 Skill 都是独立 `SKILL.md`，复制到 agent 的 skills 目录即可自动触发。

| Skill | 触发场景 | 解决什么问题 |
| --- | --- | --- |
| [interest-card-ai-playtest-gate](interest-card-ai-playtest-gate/SKILL.md) | 发布前最后验收；用户说「你自己先玩一遍」「试玩通关再发布」 | **AI 自己逐关实打通关**：提示/悔棋过关、逐关截图、按钮点通、console 零报错 |
| [interest-card-portrait-layout](interest-card-portrait-layout/SKILL.md) | 兴趣卡落地页布局、自适应棋盘、安全区、顶栏遮挡、点击失效 | 竖盘转置、实测公式、flex 约束、动态安全区、结算浮层、验收规程 |
| [interest-card-level-design](interest-card-level-design/SKILL.md) | 设计/调整关卡与 AI 难度、改关卡数量 | 尺寸递进、困难只放人机、由 `LEVELS.length` 派生、改关同步清单、逐关可通关验收 |
| [interest-card-character-ip](interest-card-character-ip/SKILL.md) | 做/改卡通角色吉祥物、参考开源角色、版权自查 | 版权红线识别、同画风结构变种、多部件替换、全链路替换旧形象 |
| [interest-card-release-ops](interest-card-release-ops/SKILL.md) | 改完代码要校验、截图、预检、发布；沙盒报错 | 正确命令顺序、首发确认、503/504/会话超时排查、为什么不能重登/不能换云电脑 |

## 安装

```bash
# 以豆包/workspace 技能目录为例
mkdir -p ~/.doubao/agent_mode/workspace/.skills
cp -r skills/interest-card-ai-playtest-gate ~/.doubao/agent_mode/workspace/.skills/
# 项目级（例如已有 .agents/skills/ 的兴趣卡工程）
cp -r skills/<name> <工程目录>/.agents/skills/
```

## 建议组合用法

- 新做一张竖屏小游戏兴趣卡：`portrait-layout` 出草图 → `level-design` 定关卡 → `character-ip` 定角色 → 编码 → `ai-playtest-gate` 自己打通关 → `release-ops` 走校验/预检/发布。
- 改一张已有卡：`portrait-layout` 修布局 → `level-design` 改关 → `ai-playtest-gate` 重打 → `release-ops` 发布。
