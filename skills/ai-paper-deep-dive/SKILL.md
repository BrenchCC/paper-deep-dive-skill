---
name: ai-paper-deep-dive
description: Generate or revise rigorous Chinese HTML deep dives for research papers across machine learning, vision, NLP, speech, multimodal/generative AI, agents, reasoning, reinforcement learning, robotics, Embodied AI, systems, safety, and evaluation. Accept a title, PDF, arXiv ID/URL, DOI, or existing output directory; extract sourced figures, maintain references.bib and sources.yaml, and compile a readable PDF directly from HTML.
---

# AI Paper Deep Dive

需要复刻博客 MDX 排版时，先阅读 `references/blog-mdx-style.md`，并读取并按需复制
`assets/components/algorithm.html`。后者是正式内置的 Algorithm/AlgorithmStep 静态组件片段，
无需安装 Astro、MDX、npm 包或其他运行时组件；禁止以裸 fenced pseudocode 替代它。

输出唯一正文源文件为 `article.html`，PDF 由该 HTML 使用 Chromium 直接打印得到 `article.pdf`。不要创建或要求 Markdown、LaTeX、Pandoc、XeLaTeX 或 Biber 源文件。保留 `references.bib`（便于统一引用与后续迁移）和 `sources.yaml`（事实与图表溯源）。默认中文，保留关键 English terms；不设固定页数。

## 工作流

1. 首先运行 `python scripts/check_environment.py`。缺依赖时先运行安装脚本查看计划；需要管理员权限时请求确认，再执行 `--apply` 并复查。
2. 规范化输入。标题可尝试检索；无法唯一确认时明确标记并请求 arXiv/DOI/PDF。输出目录名优先使用用户指定名、官方简称或论文标题 slug。
3. 用 `scripts/prepare_output.py` 初始化独立目录。多篇论文直接并列于 `outputs/<paper-name>/`，不要添加 batch 时间轴或 `papers/` 层级。
4. 阅读 `references/article-structure.md` 和领域 checklist。固定主结构，按论文类型增删小节；训练、推理、控制、实验和分析不要混写。
5. 检索原论文/补充材料、官方代码、项目页、数据集与基准。每个事实使用 `【Paper】`、`【Code】`、`【Source】`、`【Analysis】` 标记；在 `sources.yaml` 记录 URL、访问日期、版本/commit、支持章节和图表出处。
6. 全面盘点论文 figures/tables/subfigures，优先下载 arXiv LaTeX source 并读取 `\\includegraphics` 的 `trim`/`clip` 参数；栅格图若仍有大白边，使用 `scripts/extract_figures.py autocrop` 后目视检查并记录裁剪参数。优先选取总览、核心方法、设置、主结果、消融/泛化等关键图表，HTML 用相对路径 `<figure><img src="figures/...">...来源：原论文 Figure N</figure>` 引用。
7. 直接编辑 `article.html`：使用语义化 HTML、MathML（公式）、表格和图注；正文不生成目录导航。生成算法前读取并复制 `assets/components/algorithm.html` 的结构，替换示例内容；必须保留 `<figure class="algorithm">`、`.algorithm-caption`、可选 `.algorithm-io`、`.algorithm-lines`，以及每行的 `.algorithm-step`、`.algorithm-line-number`、`.algorithm-line-content` 和 `--algorithm-indent`。引用用 `<span class="citation" data-cite="paper">[1]</span>`，键必须存在于 `references.bib`。
8. 运行 `python scripts/build_pdfs.py --paper-dir <dir>`（或 `build_html.py`）生成 `article.pdf`。脚本使用博客风格 `theme.css` 与 Chromium，支持 Linux/macOS/Windows；不要复制 PDF 冒充编译结果。
9. 运行 `python scripts/validate_output.py --paper-dir <dir>`，修复所有错误后再交付。检查 HTML、占位符、图表本地文件、引用键、来源注册和 PDF 有效性。

## HTML 元数据与版式

`article.html` 的 `<head>` 必须包含 `lang="zh-CN"`、`<title>` 以及 `paper-title`、`paper-authors`、`paper-year`、`paper-url`、`code-url`、`project-url`、`dataset-url`、`domains` 等 meta；正文标题页应展示这些数据。使用插件复制的 `theme.css`，不要依赖博客项目的组件或路径。该主题是博客 MDX 排版的静态复刻，已内置紧凑图文间距、响应式图片、表格和 Algorithm 组件样式。

## 修订与失败处理

修订时直接编辑现有 `article.html`，保留已核验来源和本地图表；重新运行构建与验证。检索、图表提取、浏览器或 PDF 失败时，读取对应 `references/troubleshooting.md`，报告证据缺口，不得猜测或用占位内容发布。

## 交付

报告每篇输出目录、`article.html`、`article.pdf`、`references.bib`、`sources.yaml`、图表目录、来源缺口、警告和实际运行的命令。
