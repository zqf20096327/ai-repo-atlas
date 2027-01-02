# jaylfc/taosmd

⭐ 91 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/jaylfc/taosmd) · 个人维护

**给本地 AI agent 的零丢失长期记忆系统，离线运行**

面向 agent 框架的本地优先记忆层：所有对话先进入只增不删的逐字归档，检索视图从归档派生；内置校验器核对每条抽取事实与其来源文本，无法支持的事实不进入召回。提供知识图谱、混合检索、每日 librarian 定时任务，并可注册多个 agent 实现索引隔离。通过 Python 包或 MCP server 接入，README 给出 agent 自动安装与手动安装两种路径。要求 8 GB+ 内存与 Python 3.10+，嵌入用 ONNX，抽取与回答默认经 Ollama 运行 Qwen3-4B，无云端依赖。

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

- append-only 零丢失归档，来源永不覆盖
- 事实校验器输出不支持事实占比并过滤召回
- 多 agent 注册隔离与框架无关的接入规则块
- LongMemEval-S Recall@5 97.0%，在 Orange Pi 5 Plus 16 GB 参考机测得

## 适用场景

- 为本地/离线环境的 AI agent 添加可审计长期记忆
- 合规要求对话不得外发 API 的 air-gapped 场景
- 在树莓派、迷你主机等低配设备上运行 agent 记忆层
- 多个 agent 共享一套记忆服务但各自隔离索引

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Framework-agnostic AI memory system. Provable, auditable memory. 97.0% Recall@5 on LongMemEval-S.**
> L17: - **On modest hardware.** Running an agent on a Pi 4B, a £170 Orange Pi 5 Plus, an Intel mini PC, an old laptop, or
> L38: The cleanest way to install taOSmd is to ask your agent to do it. Paste this message into Claude Code, Cursor, your

## 星数曲线

```mermaid
xychart-beta
    title "jaylfc/taosmd 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-13", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 85 --> 92
    line [86, 87, 88, 89, 90, 91, 91]
```

2026-12-04 86 → 2027-01-02 91（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3c5aa4795a3a` · [字段定义](../../DATASET.md)*
