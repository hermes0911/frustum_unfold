# 圆台展开 · 扇环计算器

[![Deploy to GitHub Pages](https://github.com/hermes0911/frustum_unfold/actions/workflows/pages.yml/badge.svg)](https://github.com/hermes0911/frustum_unfold/actions/workflows/pages.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Vanilla JS](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&logoColor=black)](index.html)

输入上下底周长（或直径 / 半径）与母线（或高），自动求出圆台展开扇环的内外半径、圆心角、弦长与侧面积，并绘制可导出为 SVG 的展开图。单文件、零依赖，打开网页即可使用。

**在线使用：** https://hermes0911.github.io/frustum_unfold/

![界面预览](docs/preview.png)

## 功能特性

- **两种输入模式**：`周长 + 母线` 或 `周长 + 高`，一键交换上下底
- **三种底圆表示**：周长、直径、半径
- **覆盖三种情形**：圆台（扇环）、圆锥（上底填 0，整扇形）、圆柱（上下底相等，展开为矩形）
- **完整几何数据**：上下底半径、展开外/内半径、圆心角（度与弧度）、母线、高、内外弧长、内外弦长、侧面积、展开图外接尺寸
- **交互视图**：滚轮缩放、拖拽平移、双击复位、适应窗口
- **SVG 导出**：可设置出图比例（`1:N`）与字体，导出的物理尺寸按单位换算为毫米，适配 Illustrator 等矢量软件
- **便捷复制**：点击任意数据行复制单项，或一键复制全部数据
- **明暗主题**：跟随系统深浅色自动切换
- **参数校验**：非法输入、上底大于下底、母线过小等均给出明确提示

## 计算原理

设下底周长为 `Cb`、上底周长为 `Ct`、母线为 `l`。

| 量 | 公式 |
| --- | --- |
| 下底半径 `R` / 上底半径 `r` | `R = Cb / 2π`，`r = Ct / 2π` |
| 半径差 | `dr = R − r` |
| 高 `h` | `h = √(l² − dr²)` |
| 圆心角 `θ` | `θ = (Cb − Ct) / l = 2π(R − r) / l` |
| 展开外半径 `R外` | `R外 = R · l / (R − r)` |
| 展开内半径 `R内` | `R内 = r · l / (R − r)` |
| 外弧 / 内弧长 | 分别等于 `Cb`、`Ct` |
| 外弦长 / 内弦长 | `2 · R外 · sin(θ/2)`、`2 · R内 · sin(θ/2)` |
| 侧面积 | `π · l · (R + r)` |

特殊情形：

- `R = r`（圆柱）：展开为矩形，长 `Cb`，宽 `l`，面积 `Cb · l`
- `r = 0`（圆锥）：展开为整扇形，内半径为 `0`
- 存在条件：母线必须满足 `l ≥ R − r`，否则圆台不存在

## 使用说明

1. 选择已知条件（`周长 + 母线` 或 `周长 + 高`）以及底圆的表示方式（周长 / 直径 / 半径）。
2. 填写下底、上底（圆锥填 `0`）和母线（或高）。
3. 右侧即时显示几何数据与提示，中间显示展开图；可缩放、拖拽查看细节。
4. 按需设置单位、出图比例与 SVG 导出字体，点击「下载 SVG」保存图形。

输入框支持千分位逗号、空格以及中文句号/全角点号，会自动忽略并识别。

### 导出说明

- 导出的 SVG 会写入 `width` / `height`（单位 `mm`）与 `viewBox`，按 `1:N` 出图比例缩放，可直接用于排版或矢量软件。
- 单位选「无单位」时按毫米输出。
- 「SVG 导出字体」只影响下载文件中的 `font-family`，避免 Illustrator 等软件因 `system-ui` 等 CSS 关键字报缺字体错误。
- 导出颜色取自当前页面主题，深色模式下导出的 SVG 为深色配色。

## 本地使用

无需构建、无需安装依赖，直接用浏览器打开 `index.html` 即可：

```bash
open index.html          # macOS
# 或
python3 -m http.server 8000   # 然后访问 http://localhost:8000
```

## 项目结构

```
.
├── index.html   # 全部样式、计算逻辑与绘图逻辑（单文件）
├── docs/
│   └── preview.png
├── LICENSE
└── README.md
```

技术栈：原生 HTML + CSS + JavaScript，无第三方依赖。

## 许可证

[MIT](LICENSE)
