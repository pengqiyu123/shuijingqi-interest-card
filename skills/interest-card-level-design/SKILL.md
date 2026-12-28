---
name: interest-card-level-design
description: 设计或调整抖音兴趣卡闯关关卡、AI 难度与关卡数量时使用。当用户说关卡太难/太简单/要改关数/把困难移出闯关/加关减关/调整难度曲线/改关卡文案时触发。
---

# 兴趣卡闯关关卡与 AI 难度设计

目标：关卡数量、尺寸递进、难度分配合理；每关都能被真实打完，改一处不漏改其它处。来自「水井棋围线对战」10 关→ 9 关的实际调整。

## 0. 原则

1. **尺寸由小到大递进**：1×1 到 5×4，每次只加一行或一列；同一尺寸连续两关时，后关提难度（先易后中）。
2. **困难只放人机对战**：闯关里只允许「简单 / 中等」；困难（hard）只保留人机模式的难度选择。放进去会卡人——实测提示（hard）打 hard 仅 50% 胜率。
3. **前两关用先手教学**：`aiFirst: true` 让 AI 先落一子，玩家立刻看懂玩法。
4. **提示永远给最强推荐**：玩家点「提示」时用 hard 强度算推荐落子（帮助玩家过关，不代表关卡难度）。
5. **一切从 `LEVELS.length` 派生**：进度条段数、成就表、解锁判断、存档 clamp 全部用 `LEVELS.length`，禁止手写“10 关/十关”。

## 1. 推荐关卡表（9 关，可直接复用）

| 关 | 名称 | 逻辑尺寸 | 竖盘显示 | AI 难度 | 先手 | 成就 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 热身 | 1×1 | 1×1 | simple | AI 先手 | 初出茅庐 |
| 2 | 试水 | 2×1 | 1×2 | simple | AI 先手 | 站稳脚跟 |
| 3 | 入局 | 2×2 | 2×2 | simple | 玩家 | 小试牛刀 |
| 4 | 小试 | 3×2 | 2×3 | simple | 玩家 | 步步为营 |
| 5 | 进阶 | 3×2 | 2×3 | medium | 玩家 | 半程突围 |
| 6 | 中盘 | 3×3 | 3×3 | medium | 玩家 | 中盘高手 |
| 7 | 陷阱 | 4×3 | 3×4 | medium | 玩家 | 势如破竹 |
| 8 | 高手 | 4×4 | 4×4 | medium | 玩家 | 迎难而上 |
| 9 | 大师 | 5×4 | 4×5 | medium | 玩家 | 水井棋大师（通关全部 9 关） |

```ts
export const LEVELS: Level[] = [
  { id: 1, name: '热身', cols: 1, rows: 1, aiFirst: true,  difficulty: 'easy' },
  { id: 2, name: '试水', cols: 2, rows: 1, aiFirst: true,  difficulty: 'easy' },
  { id: 3, name: '入局', cols: 2, rows: 2, aiFirst: false, difficulty: 'easy' },
  { id: 4, name: '小试', cols: 3, rows: 2, aiFirst: false, difficulty: 'easy' },
  { id: 5, name: '进阶', cols: 3, rows: 2, aiFirst: false, difficulty: 'medium' },
  { id: 6, name: '中盘', cols: 3, rows: 3, aiFirst: false, difficulty: 'medium' },
  { id: 7, name: '陷阱', cols: 4, rows: 3, aiFirst: false, difficulty: 'medium' },
  { id: 8, name: '高手', cols: 4, rows: 4, aiFirst: false, difficulty: 'medium' },
  { id: 9, name: '大师', cols: 5, rows: 4, aiFirst: false, difficulty: 'medium' },
]
```

## 2. 增减关卡时的全局同步清单

- [ ] `LEVELS`：尺寸 / 难度（闯关只能是 easy|medium）/ 名称 / `aiFirst` / id 连续
- [ ] 成就表 `LEVEL_ACHIEVEMENTS` 条数 = `LEVELS.length`，末条写「通关全部 N 关」
- [ ] 进度条：段数用 `LEVELS.map(...)` 渲染，删掉写死的段数注释/数组
- [ ] 存档兼容：读 `unlocked` 时 `Math.max(1, Math.min(LEVELS.length, Math.floor(num)))`，旧存档 > 新关数自动夹回，不丢进度
- [ ] 全项目搜「十关 / 10关 / 十 关 / LEVELS.length 写死 10」→ 改「九关 / 9关」
- [ ] 发布资料 `publish config --summary` 的关数文案同步改
- [ ] DESIGN.md、选关面板副标题（`已解锁 x / LEVELS.length`）同步
- [ ] 关卡名不重复；删掉被移除关的成就名（如「苦战」）

## 3. 难度实测方法（不靠感觉）

- 用沙箱浏览器自动化：“提示”按推荐落子循环，直到结算。自动点击约 10 秒/步，4×3 / 4×4 要 20–30 步，单关 3–5 分钟。
- 记录每关比分与结果；出现平局/失败就是该关偏难。
- 参考旧 10 关数据：前 7 关一次过`1:0、2:0、4:0、4:2、4:2、5:4、7:5`；原 4×3 苦战（hard）前两局 6:6 平、第三局 5:7 负、第四次 7:5 险胜 → 结论：困难移出闯关。
- 改了关卡表后必须**从第 1 关逐关实打通关**并截图留证（至少确认解锁链、第 N 关文案、进度条段数、最后一关解锁最终状态）。

## 4. 反模式

| 错误 | 后果 |
| --- | --- |
| 把困难难度放进闯关 | 玩家卡关，通关率崩 |
| 写死 10 段进度条 / 10 条成就 | 改关数后 UI 错位、成就错名 |
| 旧存档不 clamp | unlocked=10 但 LEVELS=9 时越界 |
| 只改 LEVELS 不改 summary/文案 | 发布页还写着「十关闯关」 |
| 改完关不重打 | 解锁链/竖盘尺寸/按钮可点没人知道 |
