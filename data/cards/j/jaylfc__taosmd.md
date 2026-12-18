# jaylfc/taosmd

⭐ 88 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/jaylfc/taosmd) · 个人维护

**本地离线 AI 智能体记忆层：零丢失存档+知识图谱+混合检索**

面向运行在 8 GB+ RAM 设备（树莓派、迷你主机、笔记本、工作站）的 AI 智能体提供长期记忆层：对话原文进入 append-only 存档且不被覆盖，摘要与结构叠加于其上；事实抽取附带校验器，将无法被源文本支持的条目排除在召回之外。提供知识图谱、ONNX 嵌入与混合检索，框架无关，通过 pip 或 setup.sh 安装，可注册多智能体并隔离索引，附 MCP 服务器可选安装。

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

- 零丢失 verbatim 存档，检索层永不覆写源文本
- 事实校验器量化 unsupported-fact 比例并过滤召回
- LongMemEval-S Recall@5 97.0%（Orange Pi 5 Plus 16 GB 参考栈）
- setup.sh 一键装 Ollama、Qwen3-4B、ONNX 嵌入模型与夜间 librarian cron

## 适用场景

- 让 Claude Code / Cursor 等编码智能体拥有持久本地记忆
- 离线或隔离网络环境下为智能体保存对话事实
- 在树莓派/迷你主机等低配设备上运行记忆层
- 多智能体场景下按 agent 标签隔离各自的记忆索引

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Framework-agnostic AI memory system. Provable, auditable memory. 97.0% Recall@5 on LongMemEval-S.**
> L17: - **On modest hardware.** Running an agent on a Pi 4B, a £170 Orange Pi 5 Plus, an Intel mini PC, an old laptop, or
> L51: The agent will pull the repo, run the install, register itself, append the per-turn rules block to its own instruct

## 星数曲线

```mermaid
xychart-beta
    title "jaylfc/taosmd 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-11-29", "2026-12-06", "2026-12-13", "2026-12-18"]
    y-axis "stars" 83 --> 89
    line [85, 84, 85, 86, 87, 88, 88]
```

2026-11-19 85 → 2026-12-18 88（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `93c156e9c118` · [字段定义](../../DATASET.md)*
