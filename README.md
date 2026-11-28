<h1 align="center">Holograph</h1>

<p align="center"><b>Type it in LaTeX. Hand it in handwritten.</b><br>
Write the solution in Markdown and LaTeX, figures included. Get it back written by hand:<br>
formulas, text and figures alike, as an iPad-style PDF or a photo of real paper.</p>

<p align="center">
<a href="LICENSE"><img alt="code: MIT" src="https://img.shields.io/badge/code-MIT-1f6feb"></a>
<a href="DATA_LICENSE.md"><img alt="data: CC BY-NC-SA 4.0" src="https://img.shields.io/badge/preset%20data-CC%20BY--NC--SA%204.0-8250df"></a>
<img alt="python 3.10+" src="https://img.shields.io/badge/python-3.10%2B-3776ab">
<a href="https://github.com/Feynman724/holograph/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Feynman724/holograph?style=social"></a>
<a href="https://blog.oppenheimer123.xyz/projects/holograph/"><img alt="project page" src="https://img.shields.io/badge/project%20page-live%20demo-2da44e"></a>
</p>

<p align="center"><img src="docs/assets/writing.gif" width="760" alt="One solution written out stroke by stroke in three of the preset hands"></p>
<p align="center"><img src="docs/assets/figure.gif" width="560" alt="A force diagram written in TikZ, drawn stroke by stroke"></p>

[中文说明](#中文说明) · [Project page with live demos](https://blog.oppenheimer123.xyz/projects/holograph/)

> ⭐ If Holograph saves you some time, please **star the repository**. It is how other students find it, and it keeps me working on it.

- **Formulas, laid out by TeX.** XeLaTeX sets every formula, table and number; the handwriting replaces each glyph and keeps it where TeX put it.
- **Figures, drawn by hand.** Force diagrams, circuits, function plots, 3D surfaces, graphs, commutative diagrams and reaction schemes you write in TikZ, pgfplots, circuitikz, tikz-cd or chemfig are drawn line by line, every label in the same hand. A whole amplifier circuit is fine. Freehand, or as if with a ruler.
- **Real strokes.** Every glyph is a pen trajectory with stroke order, joins and width, not a font. The same character comes out different every time.
- **One hand.** Chinese, English, digits, math and figure labels are written in one consistent hand: 15 preset hands, or your own.
- **Any output.** Vector PDF or PNG like an iPad notes export; or a photo, a scan-app capture or a flatbed scan, on 26 paper templates with 4 pens.
- **CPU only** for the preset hands. A GPU is needed only to build your own hand.

## Quick start

You need Python 3.10+ and XeLaTeX ([TeX Live](https://tug.org/texlive/) or [MacTeX](https://tug.org/mactex/)).

```bash
git clone https://github.com/Feynman724/holograph && cd holograph
pip install -e .                 # editable install: the code reads data/ inside the repository
holograph download               # the 15 preset hands and the symbol glyphs, ~210 MB, once
holograph render tests/courses/prob_zh.md --hand preset:neat --look pdf photo --out out/prob
```

You get `out/prob.pdf` (vector strokes, like an iPad export) and `out/prob_1_photo.jpg` (one photo per page).
<p align="center"><img src="docs/assets/looks.gif" width="420" alt="The same page as an iPad export, a photo of paper, a scan-app capture and a flatbed scan"></p>

`tests/courses/` has twenty example homeworks (calculus, linear algebra, probability, physics, chemistry, circuits, …) in Markdown and LaTeX.

## Figures, drawn by hand

<p align="center"><img src="docs/assets/figures.png" width="860" alt="Hand-drawn common-emitter amplifier, instrumentation amplifier, 3D saddle surface, weighted graph, snake lemma and reaction scheme"></p>

Force diagrams, whole amplifier circuits, 3D surfaces, graphs, commutative diagrams and reaction schemes written with **TikZ, pgfplots, circuitikz, tikz-cd or chemfig** in your solution are laid out by TeX and redrawn stroke by stroke, every label in the same hand. The figures above were drawn straight from [tests/figures/showcase_zh.md](tests/figures/showcase_zh.md). Draw them freehand (default) or as if with a ruler (`--figure-style ruler`). Pasted images (`![](plot.png)`) go on the page as they are.

## How it works

<p align="center"><img src="docs/assets/pipeline.gif" width="760" alt="TeX boxes, then handwritten glyphs, then the hand's own layout"></p>

1. **Read** Markdown + LaTeX (or a `.tex` file) with pandoc.
2. **Typeset** every formula with XeLaTeX and keep each glyph's box.
3. **Write** each glyph as a pen trajectory: Chinese characters from a style-conditioned generator ([SDT](https://github.com/dailenson/SDT)), symbols from real handwritten strokes ([MathWriting](https://arxiv.org/abs/2404.10690)); a fresh draft for every occurrence.
4. **Loosen** the layout the way a hand does: size and baseline drift, spacing, slant, fractions a little off-centre (a page-style layer measured on real pages).
5. **Ink** with a pen model (gel, ballpoint, fountain, pencil) on a paper template, then export as a PDF, a PNG, a photo or a scan.

More in [docs/how-it-works.md](docs/how-it-works.md).

## Fifteen hands, or yours

<p align="center"><img src="docs/assets/hands.jpg" width="860" alt="The same solution in six of the preset hands"></p>

Switch the hand with `--hand`: from `neatest` to `hurried`, `round`, `slanted`, `cursive`, `big`, `small` and more (`holograph hands` lists all fifteen). Each is a blend of several writers, so none is a real person's handwriting. Or [build your own](#your-own-hand) from homework you wrote on an iPad.

## Why not a handwriting font?

<p align="center"><img src="docs/assets/comparison.png" width="820" alt="Printed, a handwriting font, font + jitter, and Holograph"></p>

A font gives you the same glyph every time and leaves the math printed. Bending a font's strokes with noise helps a little, but the shapes are still the font's. Holograph writes with pen trajectories, so every 的 and every *x* is a new draft, and the formulas are in the same hand as the text.

## Usage

```bash
holograph hands                  # preset hands (and your own profiles)
holograph papers                 # paper templates
holograph render hw.tex --hand preset:hurried --paper grid5_blue --look photo --desk wood \
                 --pen gel-blue --messy 1.5 --header "Alice 2023010101 Physics" --page-numbers --out out/hw
```

| Option | What it does |
|---|---|
| `--hand` | `preset:<name>`: `neatest`, `neat`, `neat_slim`, `neat_round`, `neat_slant`, `neat_square`, `round`, `tall`, `wide`, `upright`, `slanted`, `cursive`, `hurried`, `big`, `small`; or the name of your own profile |
| `--paper` | a paper template (`holograph papers`); dark papers exist on screen only |
| `--look` | any of `ipad` (PNG), `pdf` (vector), `photo`, `scan`, `scanapp`; default `ipad pdf` |
| `--pen`, `--ink`, `--pen-width` | `gel`, `ballpoint`, `fountain`, `pencil`, with an ink: `gel-blue`, or `--ink r,g,b` / `#rrggbb` |
| `--desk`, `--stock`, `--deform`, `--light` | photos: desk (`wood`, `white_desk`, `cloth`, `book`, `stack`), paper stock, curl / crease / folded corner, light |
| `--messy` | layout from tidy (0) to hurried (3), default 1; `--messy-text` and `--messy-math` set prose and formulas apart |
| `--header`, `--page-numbers` | a header line on the first page; page numbers |
| `--strikeouts`, `--figure-style` | a share of words written wrong and crossed out; figures freehand or with a ruler |
| `--pages`, `--seed` | at most this many pages; another seed writes the same homework differently |
| `--config hw.toml` | the same options in a TOML / JSON file; the command line wins |

```toml
# hw.toml
input = "hw.md"
hand = "preset:neat"
paper = "dots5"
look = ["pdf", "photo"]
pen = "ballpoint-darkblue"
out = "out/hw"
```

What the input may contain (multi-line derivations, cases, matrices, `\ce{}` chemistry, `siunitx` units, tables, numbered sub-questions, proofs, code, TikZ / pgfplots / circuitikz figures drawn by hand, pasted images) is listed in [docs/input.md](docs/input.md).

<p align="center"><img src="docs/assets/samples.jpg" width="900" alt="Pages in different hands, papers and looks"></p>

## Your own hand

Build a profile from homework you wrote on an iPad (GoodNotes, Notability, Notes … exported as PDF), and fill in letters, digits and symbols with a one-page glyph sheet:

```bash
holograph profile --pdfs my_homework/ --name alice              # minutes; --mode quality fine-tunes (< 30 min)
holograph profile --sheet filled_sheet.pdf --name alice         # or a photo of the printed sheet, or the web sheet's JSON
holograph sheet --out sheets/                                   # blank sheets (PDF + a web page) to send to others
holograph render hw.md --hand alice --out out/hw
```

This needs an NVIDIA GPU and the models listed in [docs/own-hand.md](docs/own-hand.md). Chinese needs a few hundred of your characters before it looks like you. Your homework, sheets and profile stay on your machine (`data/p3/<name>`, ignored by git).

## Data, models and licences

- **Code**: [MIT](LICENSE).
- **Preset hands and symbol glyphs** (`holograph download`): [CC BY-NC-SA 4.0](DATA_LICENSE.md), non-commercial. They contain characters generated by SDT and handwritten symbols from MathWriting (CC BY-NC-SA 4.0). They contain **no CASIA data**: the generators were trained on CASIA-OLHWDB (research use only), but the released hands hold only generated drafts, MathWriting strokes and page-style statistics.
- Each preset blends several writers, so it is no real person's handwriting.
- Output written with the preset hands follows the data licence: **non-commercial use**.
- Dependencies keep their own licences; note that **PyMuPDF is AGPL-3.0** and the bundled pandoc is GPL. See [NOTICE.md](NOTICE.md). Images in `docs/assets/` are CC BY-NC-SA 4.0.

**Please use it honestly.** Holograph makes documents that look handwritten. Where handwriting is required as proof that you did the work yourself, submitting its output as your own handwriting is dishonest.

## Citation

```bibtex
@software{holograph2026,
  title  = {Holograph: LaTeX solutions, handwritten},
  author = {Sun, Feynman},
  year   = {2026},
  url    = {https://github.com/Feynman724/holograph}
}
```

Contributions are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).

Built on [SDT](https://github.com/dailenson/SDT) (Dai et al., CVPR 2023), [MathWriting](https://arxiv.org/abs/2404.10690) (Gervais et al., 2024), [CASIA-OLHWDB](https://nlpr.ia.ac.cn/databases/handwriting/Home.html) (Liu et al., ICDAR 2011) and [Make Me a Hanzi](https://github.com/skishore/makemeahanzi).

---

## 中文说明

**Holograph**：用 Markdown + LaTeX（或 `.tex`）写好的作业解答，连公式带图，自动写成手写的样子：像 iPad 导出的 PDF，或者像拍真纸的照片、扫描件。

> ⭐ 觉得有用的话，请点右上角的 **Star**。别的同学能因此搜到它，我也更有动力接着改。

- 公式、表格、编号由真正的 XeLaTeX 排版，手写只替换字形，不改位置。
- **图也一笔一笔画出来**：解答里用 TikZ、pgfplots、circuitikz、tikz-cd、chemfig 写的受力图、电路图、函数图、三维曲面、带权图、交换图、反应方程式，都会手绘出来，标注也是同一只手。整张放大电路、蛇引理这种大图也行，源码见 `tests/figures/showcase_zh.md`。默认徒手画，加 `--figure-style ruler` 就像用了尺子。
- 每个字都是一段笔尖轨迹，不是字体；同一个字每次写得都不一样。
- 中文、英文、数字、公式、图里的标注出自同一只手：15 套预设字迹随 `--hand` 切换（最工整、工整、圆润、右斜、连笔、潦草、字大、字小……），也可以建自己的。
- 26 种纸张、4 种笔，照片可调桌面、光照、卷边和折痕；用预设字迹只需要 CPU。

**上手**（需要 Python 3.10+ 和 XeLaTeX：TeX Live 或 MacTeX）：

```bash
git clone https://github.com/Feynman724/holograph && cd holograph
pip install -e .            # 国内可加 -i https://pypi.tuna.tsinghua.edu.cn/simple
holograph download          # 下载 15 套预设字迹和符号字形，约 210 MB，只需一次
holograph render tests/courses/prob_zh.md --hand preset:neat --look pdf photo --out out/prob
```

- `holograph hands`、`holograph papers` 列出字迹和纸张；`holograph render -h` 看全部选项（上面英文表格里有说明）。
- 下载慢时，可以在浏览器里打开 [Releases](https://github.com/Feynman724/holograph/releases) 手动下载数据包，再运行 `holograph download --file <数据包>`。
- 用自己的字迹：交几份 iPad 手写作业 PDF，`holograph profile --pdfs 我的作业/ --name 张三`；字母、数字、符号用收集单补（`holograph sheet --out 收集单/`）。需要 NVIDIA GPU，见 [docs/own-hand.md](docs/own-hand.md)。你的作业、收集单和字迹档案只留在自己的机器上。
- 能写什么：多行推导、分段函数、矩阵、化学方程式、单位、表格、编号小题、证明、代码，TikZ / pgfplots / circuitikz 画的图会画成手绘的样子，见 [docs/input.md](docs/input.md)。
- **许可**：代码 MIT；预设字迹和符号字形是 CC BY-NC-SA 4.0，仅限非商业使用。依赖库各有许可，其中 PyMuPDF 是 AGPL-3.0，见 [NOTICE.md](NOTICE.md)。数据包里没有 CASIA 的原始数据，只有模型生成的字、MathWriting 的符号笔迹和统计参数。
- **请诚实使用**：需要本人亲笔书写来证明是自己完成的场合，不要把它的输出当作自己的手写交上去。

项目主页和在线演示：<https://blog.oppenheimer123.xyz/projects/holograph/>

---

<p align="center">⭐ <b>Star</b> it if it helped · 有用的话点个 Star · <a href="https://github.com/Feynman724/holograph/issues">Issues</a></p>
