# agent.md — 像素黄金矿工（Pixel Gold Miner）

> 给接手本项目的 AI / 开发者：先读这份文件，再改代码。  
> 当前版本：**v1.0**（2026-12-26） · 维护语言：中文 · 交付形态：单文件离线 HTML + 聊天内嵌版本。

---

## 1. 项目概览

一个**像素风格黄金矿工**小游戏：蓝天白云下，矿工站在矿洞口甩钩，限时抓取金块、钻石、神秘福袋等矿物，达标后进入商店购买下一关道具，关卡无尽。

- **技术栈**：原生 HTML + CSS + JavaScript，无框架、无构建步骤、无外链资源、无网络请求。
- **画布**：`480 × 270` 逻辑像素，CSS 等比放大，`image-rendering: pixelated`；桌面最大宽度 `1000px`。
- **美术**：全部程序化绘制。Canvas 2D 负责场景、角色、矿物与粒子；少量内联 SVG 负责 Logo 与按钮图标；商店图标用 32×32 Canvas 像素画。
- **音频**：WebAudio 合成音效，无音频文件、无背景音乐；音频不可用时静默降级。
- **核心体验**：蓝天白云与分层矿洞、像素矿工与 A 字绞盘、7 类矿物、限时达标、达标后可选“继续淘金 / 收工结算”、3 件商店道具、失败/重开/返回标题、最高纪录（仅内存）。

---

## 2. 交付物与文件角色

| 文件 | 角色 | 是否手改 |
| --- | --- | --- |
| `pixel-gold-miner.html` | **唯一源码**。聊天内嵌 fragment：无 `doctype/html/head/body` 外壳，根节点 `#pixel-gold-miner`，样式全部作用域化 | ✅ 只改这个 |
| `gold-miner.html` | **离线可玩完整 HTML**，由 `export.py` 生成（约 124 KB） | ❌ 生成物，不手改 |
| `output/visualizations/viz-277f43ec4d0098bc57cee59436137fb6ae81b290676bf657ce331b5870db5a47.html` | **已发布的聊天内版本**，由 `publish.py` 生成，不可变 | ❌ 不手改 |
| `agent.md` | 项目说明、数值口径、协作规范与验收记录 | ✅ 规则/接口变化时同步更新 |

说明：

- `output/` 是发布脚本生成的目录，不是默认工作目录；不要手动整理、重命名或删除其中已发布文件。
- 本项目没有 `package.json`，不要为小游戏引入 npm、打包器或 UI 框架。
- 源码文件约 90 KB、单 `<script>` 约 60 KB；改动时保持“单文件可离线运行”的约束。

---

## 3. 快速开始

### 3.1 直接玩

- 双击 `gold-miner.html` 即可离线运行；聊天内版本由发布引用直接渲染。

### 3.2 本地预览（推荐用 HTTP，不要用浏览器打开 `file://`）

```bash
"$BOX_AGENT_PYTHON" -u -m http.server 0 --bind 127.0.0.1 --directory "$PWD"
# 读取输出中的端口，访问 http://127.0.0.1:<port>/gold-miner.html
```

### 3.3 修改源码后的发布与导出

先加载 `raccoon-visualize` 技能，再使用其脚本（以下 `<skill>` 指该技能目录）：

```bash
# 1) 发布聊天内版本；只做静态校验，不代表玩法已验证
"$BOX_AGENT_PYTHON" "<skill>/scripts/publish.py" "pixel-gold-miner.html" --title "像素黄金矿工"

# 2) 导出离线完整 HTML；目标已存在时 export.py 不会覆盖，先删除旧 gold-miner.html 再导出
"$BOX_AGENT_PYTHON" "<skill>/scripts/export.py" "pixel-gold-miner.html" "gold-miner.html" --title "像素黄金矿工 · Pixel Gold Miner" --language zh
```

- 发布后把 `publish.py` 输出的完整 `raccoon-visualization` 引用原样放到最终回复；不要手写路径或哈希。
- 改动源码后必须**重新 publish + 重新 export + 浏览器回归**；只改源码不重新导出，离线版不会更新。
- 当前环境：Windows；Python 用 `$BOX_AGENT_PYTHON`；无头浏览器为 Chromium headless shell（`local_environment(capability="chromium", action="status")` 可查路径）；Playwright Python 已安装。

---

## 4. 玩法与操作

### 4.1 目标与流程

1. 每关有**本关目标金额**与**倒计时**。
2. 放钩抓取地下矿物，收钩回到矿工处后金额计入 `levelEarned`。
3. `levelEarned >= target` 即达标：可继续淘金，或点“收工结算”提前进商店；倒计时结束（含收钩宽限）时按最终本关收入判定。
4. 达标 → 商店（花 `bank` 买下一关道具）→ 下一关；未达标 → 失败页 → 重试 / 回到标题。
5. 矿洞清空后 0.85 秒自动结算：达标进商店，未达标进失败页。

### 4.2 操作表

| 操作 | 行为 |
| --- | --- |
| 点击 / 轻触矿洞、点击“放钩！”、按 `空格` | 放钩（仅 `playing` 且钩子处于 `swing` 时有效） |
| 点击暂停按钮、按 `P` 或 `Esc` | 暂停 / 继续（`playing ↔ paused`） |
| 点击喇叭按钮、按 `M` | 音效开 / 关（`aria-pressed` 同步） |
| 达标后点击“收工结算” | 钩子空闲时立即结算；钩子在外时置 `finishRequested`，等收钩并计入本次抓取后结算 |
| 倒计时归零且钩子在外 | 置 `finishPending`，不中断本次收钩，收完再判定；期间不可再放钩 |
| `Tab` / `Shift+Tab` | 弹层打开时焦点在弹层按钮内循环；关闭弹层后焦点回到 canvas |

补充：

- 焦点在按钮上按空格会触发按钮原生点击，全局键盘处理会跳过，避免“放钩”重复触发。
- 弹层打开时焦点自动移到主按钮；`Escape` 只对 `paused` 生效，不会跳过商店或结算。
- 页面切到后台（`visibilitychange` + `document.hidden`）会自动暂停 `playing`。

### 4.3 计分口径

| 字段 | 含义 | 用途 |
| --- | --- | --- |
| `levelEarned` | 本关已抓取矿物价值之和 | 本关达标判定（`levelEarned >= target`） |
| `totalEarned` | 本局累计总收入（不扣商店花费） | 失败页累计收入、最高纪录 `best` |
| `bank` | 当前总资产 = `totalEarned - 商店花费` | 商店购买力、HUD “总资产” |
| `best` | 历史最高 `totalEarned`（仅当前页面内存） | 标题页最高纪录、失败页最高纪录 |

- 商店消费只扣 `bank`，**不影响**本关已达标结果。
- 道具只对下一关生效：商店写入 `nextEffects`，进入下一关时消耗为 `levelEffects` 并清空 `nextEffects`。
- 刷新或重新加载页面后 `best` 重置为 0（fragment 沙箱没有 `localStorage`，这是有意取舍）。

---

## 5. 数值设计

### 5.1 矿物表

| type | 名称 | 基础价值 | 重量 | 碰撞半径 `r` | 绘制/备注 |
| --- | --- | ---: | ---: | ---: | --- |
| `gold_small` | 小金块 | 50 | 1.0 | 9 | 金色不规则椭圆 + 高光 |
| `gold_med` | 金块 | 100 | 1.8 | 12 | 带副矿块轮廓 |
| `gold_large` | 大金块 | 250 | 3.2 | 17 | 双矿块轮廓，最重 |
| `diamond` | 钻石 | 500 | 1.5 | 9 | 青色切面 + 闪烁星芒，高价值且回收较快 |
| `rock_small` | 小石头 | 12 | 2.2 | 11 | 灰蓝色，低价值占重量 |
| `rock_large` | 大石头 | 20 | 3.6 | 16 | 灰蓝色双块，最重 |
| `bag` | 神秘福袋 | 随机 | 1.3 | 11 | 棕色布袋 + `?`，生成关卡时确定价值 |

- 福袋价值：`{40, 80, 150, 260, 400}`，权重 `{20, 25, 25, 20, 10}`；在 `makeLevelPlan` 时用 RNG 确定，所以目标与预览可复现。
- 四叶草价值倍率只作用于**非岩石**矿物：`Math.round(value * 1.25)`；岩石不变。
- 目标按**基础总价值**计算，四叶草在运行时才提高矿物体价值，因此四叶草是纯增益，不会抬高目标。

### 5.2 关卡公式（`levelCounts` / `makeLevelPlan`）

| 类型 | 数量公式（`L` = 关卡） | 上限 |
| --- | --- | ---: |
| `gold_small` | `min(5, 4 + floor((L-1)/2))` | 5 |
| `gold_med` | `min(5, 3 + floor(L/2))` | 5 |
| `gold_large` | `min(3, 1 + floor((L-1)/2))` | 3 |
| `diamond` | `min(4, 1 + floor(L/2))` | 4 |
| `rock_small` | `min(4, 3 + floor((L-1)/2))` | 4 |
| `rock_large` | `min(2, 1 + floor(L/3))` | 2 |
| `bag` | `min(3, 1 + floor((L+1)/3))` | 3 |

- 总对象数：`L1=14`、`L2=17`、`L3=21`、`L4=23`、`L5=25`、`L6+=26`。
- 基础总价值：`totalPotential = Σ 基础价值`（含已确定的福袋价值）。
- 目标：`target = max(50, round(totalPotential × ratio / 50) × 50)`，其中 `ratio = min(0.52 + 0.015 × (L-1), 0.68)`。
- 基础限时：`baseTime = max(45, 62 - 2 × (L-1))` 秒；`levelTime = baseTime + (hourglass ? 8 : 0)`。
- 随机种子：`seed = hash(runSeed, L × 7919)`，`mulberry32` 生成；每局 `runSeed` 随机。
- 放置：x ∈ `[18+r, 462-r]`，y ∈ `[124+r, 260-r]`；先按半径从大到小，拒绝采样 1400 次（间距 5px），失败后 4px 网格兜底，再失败用 6 列网格兜底。
- 商店预览：进入商店时立即生成 `nextPlan`；下一关复用同一 plan，所以商店显示的下一关目标/基础时间与实际一致（沙漏在预览与开始时都 +8s）。
- 关卡无尽，但数量、时间和目标比例在 `L6~L12` 后封顶，不会无限膨胀。

### 5.3 钩子与运动常量

| 常量 | 值 | 含义 |
| --- | ---: | --- |
| `PIVOT_X / PIVOT_Y` | `240 / 52` | 绞盘滑轮出绳点（逻辑像素） |
| `REST_LENGTH` | `22` | 待机绳长 |
| `MAX_LENGTH` | `268` | 最大绳长 |
| `MAX_ANGLE` | `1.12 rad`（约 64°） | 单侧最大摆角 |
| `SWING_SPEED` | `2.25 rad/s` | 摆动角速度 |
| `EXTEND_SPEED` | `245 px/s` | 下钩速度 |
| `EMPTY_RETRACT` | `285 px/s` | 空钩回收速度 |
| `RETRACT_BASE` | `172` | 带物回收基准速度 |
| `MIN_RETRACT` | `46 px/s` | 带物回收最低速度 |
| `MIN_X / MAX_X / MAX_Y` | `8 / 472 / 262` | 钩端出界边界（逻辑像素） |
| `MIN_OBJECT_Y` | `124` | 矿物顶部最小 y，保证不进入摆动区 |

运动与碰撞：

- 待机摆角：`angle = MAX_ANGLE × sin(swingPhase)`；放钩时锁定 `angle`。
- 收钩回位后保留 `swingPhase`，从原相位继续摆动（不重置回中心）。
- 带物回收速度：`max(46, 172 / weight) × (glove ? 1.45 : 1)` px/s；空钩 `285 px/s`。
- 爪心 = 绳端沿当前角度前移 `4px`；命中条件 `dist(obj, 爪心) < obj.r × 0.92 + 4`，多目标时取最近。
- 视觉抓取位置：`tip + along × (4 + obj.r × 0.55)`；抓住后钩爪闭合（`spread` 从 4.8 收到 2.4）。
- 出界 / 达到 `MAX_LENGTH` / 命中矿物 → 进入 `retract`；收回到 `REST_LENGTH` 时结算本次抓取。

### 5.4 商店道具

| key | 名称 | 价格 | 效果 | 徽章文案 |
| --- | --- | ---: | --- | --- |
| `glove` | 强力手套 | $160 | 下一关收钩速度 ×1.45 | `强力手套 · 收钩 +45%` |
| `clover` | 幸运四叶草 | $140 | 下一关非岩石宝物价值 ×1.25（四舍五入） | `幸运四叶草 · 价值 +25%` |
| `hourglass` | 时间沙漏 | $120 | 下一关时间 +8 秒 | `时间沙漏 · 时间 +8s` |

- 每次进入商店，每件道具最多买 1 次；`nextEffects` 在进入下一关时消耗，不会跨关累积。
- 余额不足：按钮禁用、文案“金币不足”、样式 `.is-poor`；已购买：禁用、文案“已备好”、样式 `.is-bought`。
- 顺序由 `SHOP_ORDER = ['glove', 'clover', 'hourglass']` 决定，同时影响徽章顺序。
- 购买后若当前聚焦按钮被禁用，焦点自动移到下一个可买道具或“进入下一关”。

---

## 6. 状态机与关键流程

### 6.1 顶层状态

```text
title ──开始挖矿──▶ playing ◀──继续/恢复──▶ paused
                      │
         达标 ────────┼──────── 未达标/时间到
          ▼                       ▼
        shop ──进入下一关──▶ playing      over ──再试一次──▶ playing
                                             └──回到标题──▶ title
```

- `game.state`：`title | playing | paused | shop | over`。
- `game.screen`：`'' | title | pause | shop | over`，控制弹层显隐；`showScreen(name, focusEl)` 同步 `root.dataset.screen` 与焦点。
- 钩子 `hook.mode`：`swing → extend → retract → swing`。
- 关键标记：
  - `targetNotified`：达标提示只弹一次。
  - `finishRequested`：玩家点了收工，但钩子还在外面；收钩并结算本次抓取后进入商店。
  - `finishPending`：倒计时已归零，但钩子还在外面；收完再按最终 `levelEarned` 判定。
  - `autoFinishDelay`：矿洞清空后的 0.85 秒结算延迟。

### 6.2 更新顺序（`update(dt)`，`pixel-gold-miner.html:1764`）

- `title`：只推进 `clock`、云漂移与预览钩摆动，不跑倒计时。
- `playing`：
  1. `clock += dt`、云漂移、粒子/飘字更新、曲柄角度更新。
  2. 若未 `finishPending`：倒计时递减；最后 10 秒每秒 `tick`；归零调用 `onTimeUp()`，若已切到 `shop/over` 则立即返回。
  3. `autoFinishDelay` 倒计时：钩子空闲时递减到 0 调用 `resolveLevelEnd()` 并返回。
  4. `updateHook(dt)`：摆动 / 下钩 / 回收、碰撞、收集、可能的结算。
  5. `updateHud()`。
- `paused / shop / over`：`update` 直接返回，游戏时钟、粒子、云全部冻结；`render()` 仍可重绘静态画面。
- `resolveLevelEnd()` 统一结算：`levelEarned >= target → shop`，否则 `over`；清空粒子/飘字，避免残影留在弹层背景；达标时生成 `nextPlan` 并重置 `nextEffects`。
- `onTimeUp()`：钩子空闲立即 `resolveLevelEnd()`；钩子在外则 `finishPending = true`，提示“时间到，收钩中…”，等 `updateHook` 回到 `REST_LENGTH` 后结算。
- 矿洞清空：`updateHook` 收回最后一钩后若 `objects.length === 0`，设 `autoFinishDelay = 0.85`，到点 `resolveLevelEnd()`。

---

## 7. 代码地图（行号已核对，对应 v1.0）

> 行号以 2026-12-26 的 `pixel-gold-miner.html` 为准；改动后若偏移，以函数名为准并同步更新本表。

| 位置 | 职责 |
| --- | --- |
| `pixel-gold-miner.html:1` 起 | 根作用域 CSS（变量、HUD、画布、按钮、四类弹层、响应式、`prefers-reduced-motion`） |
| `<div id="pixel-gold-miner">` 起 | DOM：顶栏 HUD、舞台 canvas、控制栏、四类弹层（标题/暂停/商店/失败） |
| `<script>` 起 | 全部逻辑（单 IIFE，无模块依赖） |
| `pixel-gold-miner.html:874` `buildSky()` | 预渲染天空：6 段蓝 + 抖动过渡、像素太阳与光芒、飞鸟 |
| `pixel-gold-miner.html:938` `buildTerrain()` | 预渲染地形：雪山、草坡、树、花草、6 层土壤、噪点、卵石、树根 |
| `pixel-gold-miner.html:1046` `drawCloud()` | 6 朵动态白云的像素块绘制（主云 + 蓝白底阴影） |
| `pixel-gold-miner.html:1107` `drawMiner()` | 22×27 像素矿工矩阵精灵（黄帽、白胡、红袖、蓝背带裤、靴子） |
| `pixel-gold-miner.html:1232` `drawObject()` | 金块/钻石/石头/福袋分发；闪烁星芒按 `clock` 与 `seed` 触发 |
| `pixel-gold-miner.html:1292` `makeLevelPlan()` | 关卡数量、福袋价值、目标、限时、放置与 `nextPlan` 预览 |
| `pixel-gold-miner.html:1493` `showScreen()` | 弹层显隐、焦点、`dataset.screen`；配套 `trapFocus()` |
| `pixel-gold-miner.html:1527` `startLevel()` | 消耗 `nextEffects`、应用手套/四叶草/沙漏、重置钩子/粒子/UI、聚焦 canvas |
| `pixel-gold-miner.html:1586` `launch()` | 放钩入口与合法性校验 |
| `pixel-gold-miner.html:1597` `requestFinish()` | 收工结算入口：空闲立即结算，否则 `finishRequested` |
| `pixel-gold-miner.html:1605` `collectObject()` | 移除对象、累计三套金额、飘字/粒子/音效、达标提示、最高纪录 |
| `pixel-gold-miner.html:1629` `onTimeUp()` | 时间到：空闲结算，否则 `finishPending` |
| `pixel-gold-miner.html:1638` `updateHook()` | 摆动、下钩、碰撞、回收、收集、清空延迟触发 |
| `pixel-gold-miner.html:1691` `resolveLevelEnd()` | 统一结算：shop/over、清残影、生成 `nextPlan`、焦点 |
| `pixel-gold-miner.html:1733` `renderShop()` | 商店标题/摘要/下一关按钮文案；配套 `updateShopItems()` |
| `pixel-gold-miner.html:1739` `buyShopItem()` | 扣 `bank`、写 `nextEffects`、按钮状态、焦点迁移 |
| `pixel-gold-miner.html:1764` `update(dt)` | 主更新循环（见 6.2） |
| `pixel-gold-miner.html:1803` `render()` | 每帧绘制顺序：天空 → 云 → 地形 → 绞盘 → 矿物 → 绳 → 抓取物 → 钩 → 矿工 → 曲柄 → 粒子/飘字 |
| `pixel-gold-miner.html:1866` `snapshot()` | QA 快照；配套 `window.__pixelGoldMiner` 自动化钩子 |
| `pixel-gold-miner.html:1904` `init()` | 构建背景、商店图标、标题预览场景、绑定首屏与启动 rAF |

### 7.1 关键 DOM ID

- 画布与舞台：`gm-canvas`、`gm-stage`、`gm-toast`。
- 顶栏 HUD：`gm-level`、`gm-earned`、`gm-target`、`gm-time`、`gm-bank`、`gm-progress-box`、`gm-time-box`、`gm-progress-fill`、`gm-time-fill`。
- 工具/操作：`gm-sound-btn`、`gm-pause-btn`、`gm-launch-btn`、`gm-finish-btn`、`gm-effects`。
- 弹层：`gm-overlay`、`gm-screen-title`、`gm-screen-pause`、`gm-screen-shop`、`gm-screen-over`。
- 标题：`gm-start-btn`、`gm-best-title`。
- 暂停：`gm-resume-btn`、`gm-restart-btn`。
- 商店：`gm-shop-heading`、`gm-shop-bank`、`gm-shop-summary`、`gm-shop-grid`、`gm-shop-next-hint`、`gm-next-btn`；每个 `.gm-shop-item[data-item]` 内含 `canvas[data-icon]` 与 `.gm-item-buy`。
- 失败：`gm-over-heading`、`gm-over-reason`、`gm-over-level`、`gm-over-total`、`gm-over-best`、`gm-retry-btn`、`gm-home-btn`。

> 不要随意改 ID：`dom` 映射、焦点逻辑、CSS 与 QA 脚本都依赖它们。新增 ID 时同步检查重复与引用缺失。

---

## 8. 修改指南

### 8.1 必须遵守的约束

- **只改 `pixel-gold-miner.html`**；`gold-miner.html` 与 `output/visualizations/*.html` 都是生成物。
- 保持 fragment 约束：无 `doctype/html/head/body`；样式以 `#pixel-gold-miner` 作用域；无外链脚本/字体/图片、无 `fetch`、无表单提交、无嵌套 iframe；按钮写 `type="button"`；不依赖 `localStorage/sessionStorage`。
- 保持根 ID `#pixel-gold-miner` 与 canvas `480 × 270`；不要对 canvas 开平滑。
- 像素图形用 `px()` / `pixelEllipse()` / `pixelLine()` / `drawPixelText()` 的整数坐标绘制，避免抗锯齿矢量边；保持“低分辨率逻辑画布 + CSS 像素化放大”的路线。
- 背景静态层只在 `buildSky()` / `buildTerrain()` 里生成一次；不要在 rAF 中重建背景或频繁 `innerHTML`。
- 所有外部输入/随机只走 `mulberry32` 种子随机（关卡、云）；粒子可用 `Math.random()`，但不要影响关卡可复现性。

### 8.2 常见改动怎么做

| 需求 | 要改的位置 | 注意点 |
| --- | --- | --- |
| 新增矿物 | `TYPES`、`levelCounts`、`makeLevelPlan` 生成顺序、`drawObject` 对应绘制函数、`kindColors`、音效/飘字分支、`agent.md` 5.1 | 目标由总价值自动计算；确认 `r` 与放置不重叠；新增类型要能在 `snapshot().objects` 中看到 |
| 调整平衡 | `levelCounts`、目标 `ratio`、`baseTime`、`RETRACT_BASE/MIN_RETRACT`、`SHOP_ITEMS.price` | 保持 `ratio ≤ 0.68`，确保目标低于基础总价值；同步更新 `agent.md` 第 5 节 |
| 改画面/配色 | `buildSky`（天空/太阳/飞鸟）、`buildTerrain`（山/草/土）、`drawCloud`、`drawMiner`（矩阵与 `MINER_PALETTE`）、`drawGold/Diamond/Rock/Bag`、`drawWinch/Crank/Rope/Hook` | 保持前景与土层对比；矿工矩阵每行必须 22 字符；云在 `terrainCanvas` 之前绘制才会在山后；改后重跑截图目检 |
| 新增道具 | `SHOP_ITEMS` + `SHOP_ORDER`、HTML 商店按钮（`data-item` + `data-icon` canvas + `.gm-item-buy`）、`drawIcon`、`startLevel` 应用、`updateHook` 效果、`renderEffectChips` 文案、`updateShopItems` 状态、`agent.md` 5.4 | 只通过 `nextEffects → levelEffects` 生效；不要直接改 `levelEarned` 或跳过 `bank` 扣款 |
| 新增弹层/界面 | HTML `section.gm-card`、`SCREENS`、`showScreen`、`trapFocus`、`updateHud` 按钮状态、`snapshot` 暴露关键字段 | `hidden` 已被 `[hidden] { display:none !important }` 兜底；主按钮要能接住焦点 |
| 调整响应式 | CSS `@media (min-width:780px)`、`max-width:780px/640px/560px/380px`、竖屏提示 | 桌面弹层绝对定位只覆盖游戏根；<780px 用 fixed 覆盖视口；<560px 隐藏“空格/或/P/M”提示；确保 `scrollWidth <= innerWidth` |
| 改音频 | `tone()` / `sfx(name)` | 保持 `try/catch` 与 `game.soundOn` 静默；不引入音频文件或自动播放 BGM |

### 8.3 视觉与响应式规范

- 调色板：天空 6 段蓝 `#2e7de0 → #c8efff`；云 `#ffffff` + 底阴影 `#c3e4ff`；草 `#58bd4f / #8fe05a / #2e7f3e`；土 6 层 `#80502a → #452511`；金 `#ffd23f / #f2b21d / #fff3a6`；钻石 `#7deeff / #4ad5f4 / #125a7f`；石头 `#aab4c6 / #596276`。
- 场景层次（由后到前）：天空缓存 → 6 朵动态云 → 地形缓存（雪山/草坡/树/花草/土壤）→ 绞盘 → 未抓取矿物 → 绳 → 抓取物 → 钩爪 → 矿工 → 曲柄 → 粒子/飘字。
- 弹层：桌面 `≥780px` 为 `position:absolute` 只盖住游戏根，页面外部保持干净；`<780px` 为 `position:fixed` 覆盖视口并支持内部滚动，避免小屏卡片被裁切。
- 移动端：`<560px` 操作按钮占满一行；`<640px` 商店从三列改为单列横排；竖屏提示“横屏游玩更顺手”。实测导出页 390 宽时 canvas 为 334×188，仍可点击游玩。
- 可访问性：原生 `button`、`aria-label` / `aria-pressed`、`role="dialog"` + `aria-modal="true"`、焦点陷阱、`role="status"` + `aria-live="polite"` 的 toast、`:focus-visible` 高对比轮廓、`prefers-reduced-motion` 关闭过渡/动画/云漂移。

### 8.4 修改后必须更新 `agent.md`

出现以下变化时同步本文档，避免留下过期数字：

- 操作方式、状态机、流程分支（如收钩宽限、自动结算延迟）变化；
- 矿物/关卡/商店/钩子数值或公式变化；
- `window.__pixelGoldMiner` 接口、DOM ID、文件角色、发布流程变化；
- 新增验收结果或已知限制。

---

## 9. QA 钩子与验收

### 9.1 `window.__pixelGoldMiner`（自动化/回归专用）

| 方法 | 说明 |
| --- | --- |
| `snapshot()` | 返回当前状态快照：`state/screen/level/levelTime/timeLeft/target/levelEarned/totalEarned/bank/best/hook/objects/effects/nextEffects/nextPlan/finishPending/finishRequested/clouds/soundOn/toast` |
| `start()` | 开始新一局（等价点击“开始挖矿”），返回快照 |
| `launch()` | 尝试放钩，返回快照（非法状态不生效） |
| `finish()` | 尝试收工结算，返回快照 |
| `pause()` / `resume()` | 暂停 / 继续，返回快照 |
| `retry()` / `home()` | 重开 / 回标题，返回快照 |
| `buy(key)` | 仅 `shop` 生效；返回 `{ ok, snapshot }` |
| `nextLevel()` | 仅 `shop` 生效；进入下一关，返回快照 |
| `setTime(seconds)` | 仅 `playing` 生效；把 `timeLeft` 设为指定值，便于测试时间到边界 |
| `advance(seconds)` | 以 ≤`1/60s` 步长同步推进并 `render()`；只在 `playing/title` 推进，其他状态直接返回；用于免等待回归，不替代真实点击/计时测试 |

> 钩子始终挂载，不影响正常游玩；它只操作本游戏状态，不读写宿主或外部系统。

### 9.2 已执行验收（2026-12-26，Chromium headless shell + Playwright）

| 项目 | 结果 |
| --- | --- |
| 静态检查 | `node --check` 通过；42 个 `id` 无重复；39 个 `$()` 引用无缺失；矿工精灵 27 行 × 22 列；`publish.py` 校验通过 |
| 桌面 1200×900 | 标题 / 游戏 / 达标 / 商店 / 暂停 / 失败 / 第二关截图目视通过；`console` 与 `pageerror` 为空 |
| 蓝天白云取样（标题 canvas） | 画布共 129,600 px；取样计数：蓝 33,320、近白 4,557、金 3,093、棕 69,739（判定区间可重叠，仅作蓝白与金矿实际渲染的存在性证据） |
| 抓取与计分 | 自动瞄准抓取使 `levelEarned` 增长、`objects` 减少；达标后出现“收工结算”，`finish` 进入 `shop` |
| 时间到宽限（达标） | 时间归零时钩子在外 → `finishPending=true`，收钩抓到钻石后 `$510 → $1010 ≥ $800`，进入 `shop` |
| 时间到宽限（未达标） | 时间归零时钩子在外 → 最终收入 `$100 < $750`，进入 `over`；重试、回标题正常 |
| 商店与资产 | L1 `$944` → 买手套 `$784`；按钮“已备好”并禁用；下一关 `effects.glove=true`、`bank=784`、`levelTime=60` |
| 道具数值 | 三件全买后 L2 `levelTime=68`；钻石 625、金块 125/313、小金块 63、福袋 188/500、岩石不变；带物测速（基础 → 手套）`172 → 249.4 px/s`，比值 1.45 |
| 道具消耗 | L1 不买直接下一关：`effects` 全 false、`levelTime=60`、徽章隐藏；L2 只买沙漏：L3 `levelTime=66`、`effects.hourglass=true`、其余 false |
| 暂停 | 真实点击暂停后 500ms `timeLeft` `59.35 → 59.35`；恢复后继续下降；`P` / `Esc`、空格放钩、`M` 音效、标题 `Tab` 焦点循环通过 |
| 移动端 390×844 | `docW=390` 无横向滚动；标题 / 游戏 / 商店无溢出；商店卡片 370×502 完整显示；关卡提示 119×27，底边 212 < 矿工顶部 218，不遮挡矿工 |
| 减少动态偏好 | `reduced_motion=reduce` 下可正常开始与推进，无报错 |
| 发布版 | `output/visualizations/viz-277f...html` HTTP 加载成功；加载后 `state=title`、14 对象、6 云；点击开始进入 `playing`，无报错 |

### 9.3 每次改动后的回归清单

1. **静态**：抽取 `<script>` 做 `node --check`；检查重复 `id`、缺失 `id`、`MINER_ROWS` 行宽、`publish.py` 校验。
2. **桌面主流程**：开始 → 放钩抓取 → 达标 → 收工 → 商店买/不买 → 下一关道具消耗 → 暂停冻结 → 时间到/失败 → 重试/回标题。
3. **边界**：时间到且钩子在外（达标与未达标各一次）；矿洞清空自动结算；收工按钮在钩子在外时点击；余额不足按钮禁用；购买后焦点迁移。
4. **移动端**：390×844 标题 / 游戏 / 商店截图；`scrollWidth <= innerWidth`；提示条不遮矿工；按钮可点。
5. **发布**：重新 `publish.py` + `export.py`；验证离线版 HTTP 200、发布版可启动；最终回复使用最新 `raccoon-visualization` 引用。

---

## 10. 已知限制与不做的事

- 纯前端本地单机：无账号、无排行榜、无云存档、无多人、无后端。
- `best` 只在当前页面内存保存，刷新即重置；这是 fragment 沙箱无 `localStorage` 下的有意取舍。
- 无背景音乐，仅 WebAudio 合成音效；不同浏览器/设备音色可能略有差异，失败时静默降级。
- 关卡无尽，但对象数量、限时与目标比例在 `L6~L12` 后封顶，不会无限变难。
- `gold-miner.html` 是生成物；直接修改它会在下次导出时被覆盖。
- 已发布 `output/visualizations/viz-*.html` 不可变；每次重新发布都会产生新路径/哈希，最终回复必须使用最新 publish 输出，不要复用旧引用。
- 移动端竖屏 canvas 仅约 334×188（390 宽设备），推荐横屏；不要为了放大画布破坏 16:9 或引入横向滚动。
- 桌面弹层只覆盖游戏根，页面其他区域保持正常背景；`<780px` 才用 fixed 全视口弹层。改断点时同时验证 780px 两侧。

---

## 11. 变更记录

| 日期 | 版本 | 内容 |
| --- | --- | --- |
| 2026-12-26 | v1.0 | 初版：像素蓝天白云 + 分层矿洞 + 矿工绞盘、7 类矿物、限时达标、收工/收钩宽限、3 件商店道具、无尽关卡、WebAudio 音效、桌面/移动端适配、发布与离线导出、QA 钩子与验收记录。 |
