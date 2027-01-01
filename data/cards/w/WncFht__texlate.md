# WncFht/texlate

⭐ 22 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/WncFht/texlate) · 个人维护 · 中文 README

**把 arXiv 论文译成排版完好的双语中文 PDF 的工具**

输入 arXiv ID 或本地 LaTeX 源码，经解析、宏保护、增量翻译后用中文 pdfLaTeX 引擎（hjfy-pdflatex）重编译出中文 PDF，并生成句级坐标映射（sentmap.json）支撑双栏 Web 阅读器的点击联动与键盘句游标。翻译通过 BYOK 兼容 API 调用模型，占位符保护公式与引用，支持断点续传与译稿复用。提供 uv 本地安装、Docker 镜像与源码三种部署方式，附 Zotero 7 插件。本地模式仅限本机，对外服务需配置认证与配额。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生中文 pdfLaTeX 编译保留论文原模板与版面，保留 XeLaTeX 兜底
- 零 LLM 句级双语对位映射，双栏点击高亮联动、跨页不丢
- 结构化占位符保护公式引用，按块保存进度支持断点续传
- BYOK 多渠道配置，含 Zotero 7 插件与译文共享包

## 适用场景

- 把 arXiv 论文编译成双语中文 PDF 对照阅读
- 在双栏阅读器中句级对照原文与译文
- 通过 Zotero 插件把中文 PDF 回挂到文献条目

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: 输入一个 arXiv ID 或本地 LaTeX 源码，用原生中文 `pdfLaTeX` 引擎（`hjfy-pdflatex`）重编译出排版完好的中文 PDF，并在双语阅读器中实现**零 LLM 句级联动对照**。
> L16: - **模型可选**。支持通过兼容 API 使用 DeepSeek Flash 或本地 Hy-MT3。选择本地模型后，翻译失败不会触发云端模型重试。
> L44: 打开 `http://127.0.0.1:8765` 即可提交论文（也可在页面内管理多个模型渠道，或直接通过 CLI 提交：`texlate run 1706.03762 --server http://127.0.0.1:876

## 星数曲线

```mermaid
xychart-beta
    title "WncFht/texlate 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 12 --> 23
    line [13, 14, 22, 22]
```

2026-12-03 13 → 2027-01-01 22（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b907154b8823` · [字段定义](../../DATASET.md)*
