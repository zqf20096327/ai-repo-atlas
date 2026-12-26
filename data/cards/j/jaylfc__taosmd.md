# jaylfc/taosmd

⭐ 89 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/jaylfc/taosmd) · 个人维护

**本地离线运行的 AI 长期记忆系统：存档+知识图谱+混合检索**

taOSmd 是一个框架无关的 AI 记忆系统，为本地运行的 agent 提供长期记忆层。核心机制：所有对话原文先进入 append-only 档案（不覆盖不删除），检索层由档案派生；对每条抽取的事实校验其来源文本，无法支撑的事实不进入召回。组件包括零损失存档、知识图谱、混合检索，嵌入用 ONNX 模型，事实抽取与回答默认用 Qwen3-4B（经 Ollama）。要求 8 GB+ RAM 与 Python 3.10+，支持 Pi 4B、mini PC、Orange Pi 5 Plus 等，NPU/GPU 可选。提供 MCP server（pip install "taosmd[mcp]"）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零损失 append-only 档案，检索层由档案派生、永不覆盖
- 事实校验器：逐条核对来源，统计并排除无支撑事实
- LongMemEval-S Recall@5 97.0%（自述，Orange Pi 5 Plus 16 GB 实测环境）
- 支持每 agent 隔离索引与多 agent 注册，提供 MCP server

## 适用场景

- 给本地/离线 agent 挂一层可审计的长期记忆
- air-gapped 环境下不把对话发往第三方 API
- 在 Pi/mini PC 等低配硬件上运行记忆层
- 多 agent 共享一个记忆服务但各自隔离索引

## 场景标签

`Agent 记忆` `知识图谱` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Framework-agnostic AI memory system. Provable, auditable memory. 97.0% Recall@5 on LongMemEval-S.**
> L61: > **Install:** `pip install taosmd` (add the MCP server with `pip install "taosmd[mcp]"`). For a source install ins
> L70: 3. Install Ollama and pull Qwen3-4B for fact extraction + answering (2.6GB)

## 星数曲线

```mermaid
xychart-beta
    title "jaylfc/taosmd 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-06", "2026-12-13", "2026-12-26"]
    y-axis "stars" 84 --> 90
    line [85, 86, 87, 88, 89]
```

2026-11-27 85 → 2026-12-26 89（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5596e2d67580` · [字段定义](../../DATASET.md)*
