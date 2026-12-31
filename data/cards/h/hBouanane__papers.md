# hBouanane/papers

⭐ 23 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/hBouanane/papers) · 个人维护

**科研论文 AI 阅读伴侣：检索文献、整篇问答与复习记忆**

面向研究者的本地自托管论文阅读应用。按研究目标在 Semantic Scholar 与 arXiv 检索并生成阅读路线图，附 PDF 下载；阅读时可选中段落做解释、简化、翻译，答案引用原文段落与图表；支持跨全库问答、目标论文对比表、要点、测验与间隔复习。库以本地文件夹存储，兼容 Obsidian 笔记。AI 模型可选订阅（经官方 CLI）、API key 或本地模型（Ollama/LM Studio）。浏览器访问，提供 uvx/pipx/Docker/源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按目标生成阅读路线图并自动下载 PDF
- 整篇论文问答，答案引用段落与图表，不覆盖时明说
- Quick/Deep 两种问答模式，Deep 可执行保存笔记等操作（带 Undo）
- 要点、测验、间隔复习与 Recall 语义回忆

## 适用场景

- 入门新领域时让 AI 排出该读哪些论文、按什么顺序读
- 读论文时对段落和公式提问并保留对话历史
- 管理个人论文库并做间隔复习记忆
- 对比多篇论文针对同一组问题的回答

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3:  An AI reading companion for research papers.
> L27: - **Read with an AI that has the whole paper.** Select a passage and press **Explain**, **Simplify** or
> L37: choose the AI: your Claude or ChatGPT subscription, an API key, or a model running locally with Ollama or LM Studio

## 星数曲线

```mermaid
xychart-beta
    title "hBouanane/papers 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 24
    line [10, 11, 12, 13, 23, 23]
```

2026-12-02 10 → 2026-12-31 23（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `3dd311bc08ec` · [字段定义](../../DATASET.md)*
