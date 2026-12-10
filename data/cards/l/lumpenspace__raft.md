# lumpenspace/raft

⭐ 178 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/lumpenspace/raft) · [官网](https://raft.hyperplex.org) · 个人维护

**构建模拟特定人类角色 agent 的 RAG+微调工具**

RAFT 是一个 Python CLI 工具，包含微调与 RAG 检索两个阶段，用于生成模仿特定目标人物对话的 agent。可从 Substack、LessWrong、X/Bluesky、RSS、PDF 等来源自动抓取、分块、嵌入并建立检索库；训练数据生成支持 thinking 模型与引用锚定的召回机制；支持 Apple Silicon MLX、MPS/CUDA 本地 LoRA 训练及 OpenAI 兼容端点推理。作者声明该仓库为旧版本、不保证功能可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 多来源抓取导入（Substack/LessWrong/X/Bluesky/RSS/PDF），自动分块与嵌入
- 召回需逐字引用原文锚定，防止编造
- MLX/MPS/CUDA 本地 LoRA 训练支持
- 角色、辅助 LLM 与嵌入模型可分别指向不同 OpenAI 兼容端点

## 适用场景

- 为某个作者/人物构建可对话的模拟 agent
- 从公开论坛与社交媒体语料生成个性化微调数据集
- 本地 Mac 上训练人物 LoRA 适配器

## 场景标签

`RAG` `微调` · 领域:知识与检索

## 证据(README 行号)

> L101: - **Recall lives in the thinking phase.** With `raft ft:gen --thinking` (or
> L137: - **Three roles, three endpoints.** The persona model answers through
> L142:  to the OpenAI defaults — so a finetune served by `mlx_lm.server` can sit next

## 星数曲线

```mermaid
xychart-beta
    title "lumpenspace/raft 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 177 --> 179
    line [178, 178]
```

2026-11-11 178 → 2026-12-10 178（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `7f6fd40f41a1` · [字段定义](../../DATASET.md)*
