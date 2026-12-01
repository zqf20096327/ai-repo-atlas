# jaylfc/taosmd

⭐ 86 · Python · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/jaylfc/taosmd) · 个人维护

**本地离线运行的 AI 记忆系统：零损失归档+知识图谱+混合检索**

面向 Agent 与个人设备的本地优先记忆层：所有对话原文先写入只增不改的归档，知识图谱与向量索引从归档派生；每条抽取的事实回查原文验证，无法支撑的比例会报告并被排除出召回。检索采用关键词+向量混合融合，嵌入用 ONNX 模型（all-MiniLM-L6-v2 / snowflake-arctic-embed-s），事实抽取与回答用 Ollama 拉取的 Qwen3-4B，RK3588 上提供 NPU 模型。8 GB+ RAM、Python 3.10+ 即可离线运行，无云依赖。限制：pip -e 源码安装不含测试依赖，需 uv sync。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零损失 append-only 归档，记忆从不覆盖原文
- 事实验证器逐条核对抽取事实与原文并报告不可支撑率
- LongMemEval-S 上 97.0% Recall@5（Orange Pi 5 Plus 16 GB 参考机）
- 多 Agent 各自隔离索引，支持 MCP 服务器与规则块注入

## 适用场景

- 为本地/离线 Agent 提供持久记忆与历史检索
- 在树莓派、迷你主机等低配设备上运行记忆层
- 需要原文可审计、记忆不可篡改的场景
- 多 Agent 共享一个记忆服务但相互隔离

## 场景标签

`知识图谱` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Framework-agnostic AI memory system. Provable, auditable memory. 97.0% Recall@5 on LongMemEval-S.**
> L9: Most memory systems pull facts out of your conversations and throw the source away. So when a fact is wrong, nothing
> L38: The cleanest way to install taOSmd is to ask your agent to do it. Paste this message into Claude Code, Cursor, your

## 星数曲线

```mermaid
xychart-beta
    title "jaylfc/taosmd 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-20", "2026-11-26", "2026-11-29", "2026-12-01"]
    y-axis "stars" 81 --> 87
    line [82, 83, 82, 84, 85, 84, 85, 86, 86]
```

2026-10-29 82 → 2026-12-01 86（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8002efd8a6cb` · [字段定义](../../DATASET.md)*
