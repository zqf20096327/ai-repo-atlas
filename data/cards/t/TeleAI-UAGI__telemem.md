# TeleAI-UAGI/telemem

⭐ 498 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/TeleAI-UAGI/telemem) · [官网](https://teleai-uagi.github.io/telemem/) · 组织维护 · 中文 README

**Agent 长期记忆管理层：多角色隔离记忆与视频多模态记忆**

作为 agent 记忆管理层运行，可通过 `import telemem as mem0` 一行替换 Mem0，提供 add()/search() 兼容 API。核心流程为角色感知摘要→语义聚类去重→缓冲批量写入→FAISS+JSON 双存储检索，为对话中的每个角色建立独立记忆档案。在文本记忆之上提供视频→抽帧→字幕→向量库的流水线与 ReAct 式多步视频问答。默认本地运行（Qwen+FAISS），提供 MCP server（8 个工具）与 PyPI 安装。基准结果来自其自报的 ZH-4O 评测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- mem0 兼容 API，一行 import 即可替换（add/search 同参数同返回结构）
- 按角色自动建立隔离记忆档案，面向角色扮演/陪伴/NPC 场景
- 视频多模态记忆流水线：抽帧→字幕→向量库→ReAct 式视频 QA
- 提供 MCP server（8 个记忆工具，官方 MCP Python SDK v2）与 uvx 零安装运行

## 适用场景

- 为多角色虚拟 agent 系统提供隔离的长期记忆
- 客服/陪伴/创作副驾等需要长期对话记忆的助手
- 对视频内容做存储、检索与问答推理
- 用自建基准评估记忆系统（自带 LongMemEval harness）

## 场景标签

`Agent 记忆` `模型评测` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L36: TeleMem is an agent memory management layer that can be used as <mark>**a high-performance drop-in replacement for 
> L50: - 🏠 **Fully local by default** — runs end-to-end on your hardware (Qwen + FAISS); no cloud service, no paid tier, n
> L55: - **[2026-08-15] 🎉 TeleMem v1.10.0 adds first-class DeepSeek Harness support: an opt-in Cordis/MCP patch starts Tel

## 星数曲线

```mermaid
xychart-beta
    title "TeleAI-UAGI/telemem 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-06", "2026-12-07", "2026-12-17"]
    y-axis "stars" 493 --> 499
    line [494, 495, 496, 495, 496, 497, 498, 498]
```

2026-11-18 494 → 2026-12-17 498（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `07d18c45650f` · [字段定义](../../DATASET.md)*
