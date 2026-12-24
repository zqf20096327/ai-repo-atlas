# jaylfc/taosmd

⭐ 88 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/jaylfc/taosmd) · 个人维护 · 中文 README

**给本地 AI agent 的离线记忆系统：零损失归档+知识图谱+混合检索**

面向在低端或离线设备上运行的 AI agent 提供持久记忆层：所有对话原文进入只增不改的归档，记忆检索从归档派生；每条抽取的事实经校验器与原文比对，无法支撑的事实不进入召回。包含知识图谱、混合检索（关键词+向量，ONNX 嵌入）、夜间 librarian 定时任务（归档压缩/编目/图谱更新），并支持多 agent 按 agent 标签隔离索引。安装脚本自动装 Ollama、下载嵌入模型与 Qwen3-4B；最低 8 GB RAM，NPU/GPU 可选。提供 MCP server 与 agent 规则块集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零损失 append-only 归档，记忆从不覆写源文本
- 事实校验器报告无法支撑的事实占比并将其排除出召回
- 混合检索与知识图谱，嵌入模型以 ONNX 运行
- 按检测硬件生成安装提示，支持 Pi 4B/Orange Pi 5 等 8GB+ 设备

## 适用场景

- 让本地运行的编码 agent 拥有跨会话的持久记忆
- 离线/隔离环境中记录对话且保留逐字原文可查证
- 在多台小型设备间共享统一的记忆层
- 多个 agent 共存时按命名隔离各自记忆

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Framework-agnostic AI memory system. Provable, auditable memory. 97.0% Recall@5 on LongMemEval-S.**
> L51: The agent will pull the repo, run the install, register itself, append the per-turn rules block to its own instruct
> L61: > **Install:** `pip install taosmd` (add the MCP server with `pip install "taosmd[mcp]"`). For a source install ins

## 星数曲线

```mermaid
xychart-beta
    title "jaylfc/taosmd 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-06", "2026-12-13", "2026-12-24"]
    y-axis "stars" 83 --> 89
    line [84, 85, 86, 87, 88, 88]
```

2026-11-25 84 → 2026-12-24 88（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `aa55c8051256` · [字段定义](../../DATASET.md)*
