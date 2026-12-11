# Pickslant Planner

单文件网页小工具：在指板上点出一串音，自动给出 **hop 最少**的拨弦方向 + 拨片倾斜方案。

## 用法

1. 打开 `index.html`（本地双击，或部署后的 GitHub Pages 地址）。
2. 在指板上点击添加音符（0–24 品）。**6 弦在下、1 弦在上**，和标准 tab 一致。
3. 每个音右侧的 `P / L` 可切换 **picked / legato**（hammer-on / pull-off）。第一个音必须是 picked。
4. 右侧规则开关：
   - **Allow economy / sweep**：允许经济扫拨。
   - **Allow mid-phrase slant change**：允许中途换 slant（2-way pickslanting）。
   - **First note / 首音**、**Last note / 尾音**：各自可选“默认（不管）”或 4 个完整状态（`D·DWPS`、`D·UWPS`、`U·DWPS`、`U·UWPS`），用来固定首/尾的拨弦方向和 slant，方便和前后乐句拼接。和音符数/交替拨弦冲突时会提示无解。
5. 右上角两个按钮：
   - **EN / 中文**：切换界面语言。
   - **☀ / ☾**：切换白天 / 夜晚模式。
6. 下方 **PLAN** 就是结果。

> 首次打开跟随系统配色，语言默认英文。选择会写入 `localStorage`（GitHub Pages 等 http/https 环境会记住；本地 `file://` 预览在部分浏览器里刷新后会重置）。

## 图例

| 符号 | 含义 |
|---|---|
| 蓝色拨片（尖朝下） | DWPS，尖朝 6 弦 → **上拨 escape** |
| 橙色拨片（尖朝上） | UWPS，尖朝 1 弦 → **下拨 escape** |
| `∩` | 下拨 |
| `V` | 上拨 |
| 绿色品号 | escape 后的音（换弦免费） |
| 灰色品号 | trapped |
| 红色虚线 `hop` | 这次换弦需要 hop |
| 蓝色虚线 `sweep` | 顺扫方向、相邻弦的经济换弦 |
| 橙色 `↻` | 换 slant |
| 紫色 `legato` / 弧线 | 不拨弦的 hammer-on / pull-off（红色 `hop` = 拨片正挡住该弦，需要先 hop） |

## 沿弦视角四状态图

页面最下方有四张参考图：`DWPS/UWPS × 下拨/上拨`。视平面与琴弦垂直（从 1 品往 12 品看），6 根弦从左到右是 1→6；上方是 escape、下方是 trapped。拨片画成侧面压扁的形状，尖端贴着弦点、本体偏在一侧（准备拨动的姿态），并绕弦长轴旋转到与运动方向垂直；箭头绿色 = 进入 escape 区，红色 = 留在 trapped 区。每张卡片顶部同时给出谱子里的拨片图标（倾斜）和 `∩ / V`（运动），可以直接对上。

## 导出图片

页面下方的 **Export image / 导出图片** 面板可以导出 PNG，方便用标签打印机打印：

- **内容**：
  - `Tab + picks`：完整 6 弦 tab + 拨片安排。
  - `Left-hand map`：左手音位图，完整显示 6 根弦；品位范围吸附到音符所在的标准品位标记（3、5、7、9、12、15、17…、24）。音符是“方框 + 空心圆”，箭头标出音的先后顺序；重叠的箭头会分开，经过其他音符时用弧线绕开。
  - `Right-hand picks`：右手拨弦安排图，按音序显示弦位、拨片倾斜、∩/V 和连接箭头。
- **尺寸**：默认 `50 × 30 mm`（便签），也可选 A4 竖版 / A4 横版 / 自定义宽高（mm）。
- **墨色**：彩色 / 黑白。
- **DPI**：默认 600，可手动改（72–1200）。
- **线宽 / 箭头**：线宽 0.15–1.20 mm 可调（默认 0.30 mm）；箭头尖端大小 0.5–3× 可调（默认 2×）。线宽按实际打印尺寸计算，换尺寸或 DPI 不会把它变细。
- 导出图里不放标题/说明文字，只保留网格、音符、拨片和连接线。
- 预览按面板宽度缩放；导出的 PNG 按所选 DPI 输出（最长边上限 8192 px）。
- 文件名：`pickslant-<宽>x<高>mm-<dpi>dpi-<bw|color>.png`。

## 模型（简化版 single-escape）

- 换弦落在 **escape stroke** 之后 → 免费。
- 否则 → **hop**。
- **Economy**：只有同方向、**相邻**弦的换弦 → 免费 sweep；跨弦视为 trapped → 算 hop。
- **Legato** 不消耗拨弦，可以改变后续拨弦的奇偶；但 trapped 的拨片若正靠在该弦上会把弦制音，所以跨弦 legato 需要先 hop（拨片已 escape 除外）。
- 目标函数是字典序：**hop 最少 → 换 slant 最少 → 起始偏好（D + DWPS）**。

**不建模**：double escape（DBX）、零度倾斜、string hopping 本身。所以它给出的“最优”是这套两倾斜单逃逸模型内的最优，通常会落到 economy 或 2-way pickslanting 的解上。

## 部署到 GitHub Pages

1. 新建一个 repo，把 `index.html` 放到根目录。
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)`**。
3. 等一分钟，访问 `https://<你的用户名>.github.io/<repo>/`。

单文件、零依赖、无构建，直接就能跑。

## 开发

改 `index.html` 即可。求解器在 `/* ===== SOLVER START ===== */` 和 `/* ===== SOLVER END ===== */` 之间，是纯函数，可以单独抽出来做单测。

## License

GPL-2.0-or-later. See [`LICENSE`](LICENSE).

Copyright (C) 2026 Motto Yang.
