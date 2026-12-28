# 竖屏布局手册（含公式与验收）

> 适用于：抖音兴趣卡落地页里的竖屏小游戏（棋盘 / 网格类）。目标：棋盘是绝对主体、上下留白对称、顶栏不撞宿主胶囊、任何关卡都点得动。

## 1. 竖屏摆盘：先把盘转过来

竖屏手机 375×812 上，5×3 横盘每格受宽度限制很矮（只有约 207px 高），棋盘当不了主体。规则：

- 逻辑尺寸 `(cols, rows)` 不变，只改渲染方向：`transposed = cols > rows`，`dCols = transposed ? rows : cols`，`dRows = transposed ? cols : rows`。
- 人机/双人 5×3 → 显示 3 列 × 5 行；闯关按每关 `cols>rows` 转置：2×1→1×2、3×2→2×3、4×3→3×4、5×4→4×5；方形不变。
- 逻辑 ↔ 显示坐标互换：`dispH(dr,dc)=transposed?board.v[dc][dr]:board.h[dr][dc]`，`dispV`、`dispSq`、`flipMove` 同理；落子/提示/吃子动画 key 也用同一套转置映射。
- 棋盘网格 2n+1 列（点是偶数格、边是奇数格），用 `width: cell*(dCols+0.5)` + `left/top:-cell/4` 的负偏移让最外圈点正好压在棋盘框边线上。

## 2. 棋盘自适应公式（实测容器，不猜）

```ts
const scale = Math.min(vp.w / 375, 1)
const minPad = 24 * scale            // 上下各留的呼吸位（对称）
const availW = Math.min(276 * scale, stage.w)
const availH = Math.max(60, stage.h - minPad * 2)
const cellCap = mode === 'challenge' ? Infinity : 92 * scale
const cell = Math.max(28, Math.min(availW / dCols, availH / dRows, cellCap))
```

- `stage` 是 `.sjq-board-stage` 的实测宽高：`document.querySelector` 取 `getBoundingClientRect()`；小程序端用 `Taro.createSelectorQuery().select('.sjq-board-stage').boundingClientRect`；挂载后 80ms 再测一次，`vp.w/vp.h/mode/boardCols/boardRows` 变化时重测。
- 375×812 实测参考：人机/双人 3×5 格 91px、棋盘 274×456（棋盘框 290×494，占首屏可视高度约 56%）；闯关 1×2 棋盘 235×470；2×3 棋盘 276×414；3×4 276×368；4×5 276×345；1×1/2×2/3×3/4×4 均 276×276 居中。
- 320 宽按 `scale=0.853` 等比缩小，不贴边不裁底。

## 3. 页面骨架与 flex 约束（防溢出、防裁切）

落地页从上到下（人机 / 双人 / 闯关只有中间差异）：

1. `CustomNavSpace`（动态测宿主状态栏 + 胶囊行，透明占位）
2. `.sjq-nav-gap`（0.8rem 安全间距）
3. 顶栏 36px：品牌「水井棋」+ 围线棋徽标 + 三模式切换；闯关对局是「‹ 返回 / 第 N 关·名 / 选关 ›」，`.sjq-top { z-index: 5 }`
4. 难度条 28px（人机）/ 闯关 9 段进度条（由 `LEVELS.length` 派生）
5. 比分条 40px（棋盘外，当前行动方金边发光；闯关 32px 紧凑版）
6. 棋盘框 `.sjq-board-wrap`（flex:1 吃掉剩余高度）
7. 小井鱼气泡行 52px（39×52 透明立绘 + 奶油底鎏金描边气泡）
8. 提示 / 悔棋 / 重开三键 44px
9. 说明小字

关键 CSS：

```css
.sjq-board-wrap { display:flex; flex:1 1 0; flex-direction:column; align-items:center;
  min-height:0; overflow:hidden; }          /* 关键：min-height:0 + overflow:hidden */
.sjq-board-wrap.is-over { justify-content:center; min-height:288px; } /* 结算态撑高防裁切 */
.sjq-board-stage { display:flex; flex:1 1 0; align-items:center; justify-content:center;
  width:100%; min-height:0; overflow:hidden; } /* 棋盘在其中水平+垂直居中 => 上下留白对称 */
.sjq-board-box { flex:none; }
.sjq-hot { position:absolute; left:-46%; top:-46%; width:192%; height:192%; } /* 圆点热区扩大但不越界 */
```

## 4. 宿主安全区：必须动态测，禁止写死

`src/components/custom-nav-space.tsx` + `src/lib/custom-nav-layout.ts`，按优先级降级：

1. `tt.getCustomButtonBoundingClientRect({measurementUnit:'px'})` → `customNavigation.marginTop + height`（或 `capsule.bottom`）作为 `paddingTop`；`leftIcon.right` / `customNavigation.marginLeft` 作左内边距；`capsule.width+8` 或 `marginRight` 作右内边距
2. `Taro.getMenuButtonBoundingClientRect()` + `statusBarHeight`：`paddingTop = menu.bottom + max(menu.top - statusBarHeight, 0)`
3. `Taro.getSystemInfoSync()`：`statusBarHeight + 44`
4. 兜底：`44 + 44`

页面根 `.sjq-page { display:flex; flex-direction:column; min-height:100vh; }`，顶栏按钮整行落在胶囊行下方；顶部让位变大后棋盘可用高度由 flex 自动重算，不需要手改数值。

## 5. 结算浮层（扁棋盘也不裁）

- 浮层 `position:absolute; inset:8px; z-index:` 高于所有棋子/线；`overflow-y:auto`；内部所有子项与两枚 44px 按钮 `flex-shrink:0`。
- 结算态棋盘框加 `is-over { justify-content:center; min-height:288px }`：第 2 关 1×2 实测容器 186→288，浮层 341×270，两枚按钮各 168×44，全部可见可点。
- 通关奖章 / 礼花 / 成就卡只做 transform、opacity 动画，避免重排抖动。

## 6. 验收规程（每次改布局必须走）

1. 视口至少测 `375×812` 与一个更矮/更高（`390×844`、`360×780`、`320×568`）。
2. 量 `.sjq-board-stage` 顶到棋盘顶、棋盘底到 stage 底的间距，**两值相等**才过；棋盘不贴顶、不裁底。
3. 顶栏「返回 / 选关」在宿主胶囊行下方；三模式逐个点一遍。
4. 逐关检查极端棋盘：1×1、2×1（1×2 超瘦高）、5×4（4×5 最长）—— 必须真的点一次「返回」「选关」确认有响应。
5. 进结算态看浮层不裁切、按钮可点；双人不播礼花；悔棋不可用要置灰。
6. `browser read console --level error` 无报错；每张关键状态截图留证。

## 7. 反模式（踩过）

- ❌ 比分/状态塞进棋盘里的 HUD 胶囊（用户否决：拥挤、棋盘变小）→ ✅ 比分条放棋盘外
- ❌ 写死 `padding-top` / `max-height: 400px` 当棋盘高度 → ✅ 实测容器 + 公式
- ❌ 加 `flex:1` 却漏 `min-height:0` / `overflow:hidden` → 子元素越界，超瘦高棋盘时连顶栏点击都被吃掉
- ❌ 热区无限放大（192% 已够）→ 越界盖住上下按钮
- ❌ 扁棋盘结算态按原高度硬塞 → 成就卡被裁；给浮层滚动 + 结算态最小高度
