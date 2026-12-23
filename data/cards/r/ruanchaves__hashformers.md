# ruanchaves/hashformers

⭐ 79 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/ruanchaves/hashformers) · 个人维护

**给 NLP 开发者的主题标签/无空格文本切分库**

基于 Transformer 语言模型与 beam search 的主题标签及标识符切分工具，将无空格文本切分为词；可用 Hugging Face Model Hub 的语言模型，支持 RRF 融合的 segmenter/reranker 集成。以 Python 库、spaCy 组件、本地 MCP 服务器和 Agent Skill 四种形式提供，并给出可断点续跑的大文件（CSV/JSONL）批处理工作流。要求 Python 3.10+ 与 Transformers 4.46.1–5.x；CUDA 批处理为可选路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- beam search 切分，可加载 Hugging Face Hub 语言模型（含 RuGPT3 等语言专用模型）
- RRF 融合的 segmenter/reranker 集成排序
- 可选本地 MCP 服务器与 segment-hashtags Agent Skill，接入 Codex/Claude Code
- spaCy pipeline 组件形式（pip install hashformers[spacy]）

## 适用场景

- 把社交媒体主题标签切分成词用于情感分析
- 批量处理 CSV/JSONL 大文件中的标签切分任务
- 在 spaCy 流水线中加入无空格文本切分组件

## 场景标签

 · 领域:NLP 工具库

## 证据(README 行号)

> L10: **Fast, local, multilingual hashtag and identifier segmentation using
> L37: Hashformers uses language models and a beam search algorithm to segment text
> L18: - Available as a **Python library, spaCy component, MCP server, and Agent Skill**

## 星数曲线

```mermaid
xychart-beta
    title "ruanchaves/hashformers 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-17", "2026-12-22", "2026-12-23"]
    y-axis "stars" 78 --> 81
    line [79, 80, 79, 79]
```

2026-11-24 79 → 2026-12-23 79（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `dceec0e02dbb` · [字段定义](../../DATASET.md)*
