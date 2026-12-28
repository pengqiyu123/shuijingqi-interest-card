---
name: interest-card-portrait-layout
description: 做或修改抖音兴趣卡落地页里的竖屏小游戏布局时使用，尤其是三模式（人机/双人/闯关）布局、棋盘自适应、上下留白对称、顶栏避开宓主胶囊、超瘦高棋盘按钮点不到、结算浮层裁切。当用户说棋盘太挤/贴顶/留白不对称/按钮点不到/被胶囊挡住/重新摆盘布局时触发。
---

# 兴趣卡竖屏小游戏布局（棋盘为主体）

目标：竖屏手机上棋盘是绝对主体，上下留白对称，顶栏不撞宓主胶囊，任何关卡都点得动。源自「水井棋围线对战」三次真机返工。

## 0. 铁律（先看）

1. **先出草图再写代码**：三模式（人机/双人/闯关）各画一张竖屏草图让用户确认，再改代码；直接改代码返工更慢。
2. **棋盘是主体，比分条必须在棋盘外**：不要把比分/状态合并成 HUD 塞进棋盘（用户实测会嫌挤、棋盘变小）。
3. **不写死尺寸**：禁止写死顶部 padding-top、棋盘固定 px 高 / max-height，一切从实测容器推导。
4. **flex 余高容器三件套**：`flex: 1 1 0; min-height: 0; overflow: hidden;` 缺一个就可能子元素越界、超瘦高棋盘吃掉顶栏点击。
5. **任何“按钮点不到”先查层叠/热区越界，再查尺寸，最后必须在该场景实测点通**。

## 1. 竖屏摆盘（先把盘转过来）

竖屏 375×812 上，5×3 横盘每格受宽限制很矮（约 207px 高），当不了主体。规则：

- 逻辑尺寸 `(cols, rows)` 不变，只改渲染方向：`transposed = cols > rows`，`dCols = min(cols,rows)`，`dRows = max(cols,rows)`。
- 闯关每关都适用：2×1→1×2、3×2→2×3、4×3→3×4、5×4→4×5；方形不变。人机/双人 5×3 → 3 列×5 行。
- 显示坐标与逻辑坐标互换：`dispH(dr,dc)=transposed?board.v[dc][dr]:board.h[dr][dc]`，`dispV`、`dispSq`、`flipMove` 同理；落子/提示/吃子动画 key 也用同一套变换。
- 网格用 2n+1 格（点、边交替）；用 `left/top: -cell/4` 的负偏移让最外圈点压在棋盘框边线上。

## 2. 棋盘自适应公式（实测容器，不猜）

```ts
const scale = Math.min(vp.w / 375, 1)
const minPad = 24 * scale            // 上下各留的呼吸位（对称）
const availW = Math.min(276 * scale, stage.w)
const availH = Math.max(60, stage.h - minPad * 2)
const cellCap = mode === 'challenge' ? Infinity : 92 * scale
const cell = Math.max(28, Math.min(availW / dCols, availH / dRows, cellCap))
```

- `stage` = `.sjq-board-stage` 的实测宽高：`document.querySelector` 取 `getBoundingClientRect()`，小程序端用 `Taro.createSelectorQuery().select('.sjq-board-stage').boundingClientRect`；挂载后 80ms 再测一次；`vp.w/vp.h/mode/cols/rows` 变化时重测。
- 参考数值（375×812）：3×5 格 91px、棋盘 274×456；1×2 棋盘 235×470；2×3 276×414；3×4 276×368；4×5 276×345；方形 276×276 居中。

## 3. 页面骨架（从上到下）

`安全区占位` → `nav-gap` → 顶栏（返回/标题/选关 或 品牌+模式切换）→ 难度条/进度条（由关卡数派生）→ 比分条（棋盘外）→ 棋盘框（flex:1）→ 小井鱼气泡行 52px → 三键 44px → 说明小字。

## 4. CSS 模板

```css
.sjq-page { display:flex; flex-direction:column; min-height:100vh; }
.sjq-top  { position:relative; z-index:5; }             /* 顶栏永远在棋子之上 */
.sjq-board-wrap { display:flex; flex:1 1 0; flex-direction:column; align-items:center;
  min-height:0; overflow:hidden; }
.sjq-board-wrap.is-over { justify-content:center; min-height:288px; }  /* 结算态防裁切 */
.sjq-board-stage { display:flex; flex:1 1 0; align-items:center; justify-content:center;
  width:100%; min-height:0; overflow:hidden; }          /* flex 居中 => 上下留白对称 */
.sjq-board-box { flex:none; }
.sjq-hot { position:absolute; left:-46%; top:-46%; width:192%; height:192%; } /* 热区扩大但不越界 */
```

## 5. 宓主安全区：动态测，禁止写死

`CustomNavSpace` 透明占位组件 + `measureCustomNavLayout()` 四级降级：

1. `tt.getCustomButtonBoundingClientRect({measurementUnit:'px'})` → `customNavigation.marginTop + height`（或 `capsule.bottom`）作 `paddingTop`
2. `Taro.getMenuButtonBoundingClientRect()` + `statusBarHeight`：`paddingTop = menu.bottom + max(menu.top - statusBarHeight, 0)`
3. `Taro.getSystemInfoSync()`：`statusBarHeight + 44`
4. 兑底：`44 + 44`

顶部让位变大后，棋盘可用高度由 flex 自动重算，不需要手改数值；再垫一个 0.8rem 的 `nav-gap` 安全间距。

## 6. 结算浮层（扁棋盘也不裁）

- 浮层 `position:absolute; inset:8px`，z-index 高于所有棋子/线；`overflow-y:auto`；所有子项与两枚 44px 按钮 `flex-shrink:0`。
- 结算态棋盘框 `is-over { justify-content:center; min-height:288px }`（扁棋盘 1×2 实测从 186 → 288，浮层 341×270 两钮各 168×44）。
- 通关特效只做 `transform / opacity` 动画，避免重排抖动。

## 7. 验收规程（每次改布局必走）

- [ ] 视口至少测 `375×812` + 一个更矮/更高（`390×844`、`360×780`、`320×568`）
- [ ] 量“stage 顶→棋盘顶”与“棋盘底→stage 底”两个间距，**相等**才过；不贴顶不裁底
- [ ] 顶栏按钮在宓主胶囊行下方；三模式逐个点一遍
- [ ] 逐关检查极端棋盘：1×1、2×1（1×2 超瘦高）、最大关（如 4×5）——必须真的点一次「返回」「选关」确认有响应
- [ ] 结算浮层不裁切、按钮可点；双人不播单人礼花；悔棋不可用置灰
- [ ] `browser read console --level error` 无报错，关键状态截图留证

## 8. 反模式

| 错误 | 正确 |
| --- | --- |
| 比分/状态塞进棋盘 HUD | 比分条放棋盘外，棋盘占满余高 |
| 写死 `padding-top` / 棋盘固定高度 | 实测容器 + `min(...)` 公式 |
| `flex:1` 漏了 `min-height:0` / `overflow:hidden` | 三件套齐全 |
| 热区无限放大 | 192% 左右就够，越界会盖住上下按钮 |
| 扁棋盘结算硬塞 | 浮层滚动 + 结算态最小高度 |
| 光看图就说过了 | 必须实际点按钮、量间距、看 console |
