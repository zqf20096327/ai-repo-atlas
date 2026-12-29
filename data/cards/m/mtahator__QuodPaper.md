# mtahator/QuodPaper

⭐ 5 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/mtahator/QuodPaper) · [官网](https://quodlab.dev) · 个人维护

**面向科研人员的 AI PDF 阅读器，回答逐条标注页码出处**

开源 AI PDF 阅读器，支持对单篇论文、多篇打开的论文或整个文献库提问，每个回答要点附页码引用，点击可跳转到标记原文；当文献无答案时被设计为明说而非猜测。内置术语/公式/图表就地解释、多论文图表浮动钉选对比、引用图谱发现相关工作、Markdown 笔记与批注（写入 PDF 注释层）、按主题组织的文献库地图。文献发现查询使用 OpenAlex、Semantic Scholar、arXiv、Crossref、Europe PMC。提供 Windows/macOS/Linux 安装包，状态为 alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 回答逐条携带页码引用芯片，点击跳转并标记原文段落
- 支持 OpenAI、Anthropic、Ollama、任意 OpenAI 兼容服务器及本地 llama.cpp 运行 GGUF 模型
- 图表钉选浮动窗口跨论文对比，公式识别为 LaTeX，含英文离线 OCR
- 提供 ep 命令行工具与 ep-mcp MCP 服务器供脚本与 AI agent 检索文献库

## 适用场景

- 读论文时对整篇或全库提问并核对每条的原文出处
- 双击术语、公式或图表获取就地解释
- 从一篇论文出发沿引用图谱梳理文献综述
- 跨论文钉选图表并排对比结果

## 场景标签

`文档问答` `科研工具` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5:  QuodPaper is an open-source AI PDF reader for research papers.
> L19: QuodPaper reads scientific papers with you. Ask a question and each point of the answer links to the page it comes 
> L101: Connect the model you already use: **OpenAI**, **Anthropic**, **Ollama**, or any **OpenAI-compatible** server such

## 星数曲线

```mermaid
xychart-beta
    title "mtahator/QuodPaper 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-26 4 → 2026-12-29 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a137bed81174` · [字段定义](../../DATASET.md)*
