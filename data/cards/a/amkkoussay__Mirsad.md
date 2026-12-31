# amkkoussay/Mirsad

⭐ 34 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/amkkoussay/Mirsad) · 个人维护

**为多个 AI agent 提供共享记忆的 MCP 服务器**

基于 MCP 协议的共享记忆服务器：为 Claude、ChatGPT 等多个 MCP 客户端提供同一个可读写的记忆库，包含双时间轴事实、带原因与证据的决策记录、跨 agent 冲突队列（由所有者裁决）以及实时图查看器。写入路径不含 LLM，存储为单个 SQLite 文件，无需 API key 或外部服务；通过 PyPI 包以 stdio 方式接入客户端，也可源码运行提供 HTTP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双时间轴事实：更新作废不删除，可查询过去某时点的真值
- 决策作为一等单元，可用 why 查询追溯原因与被否方案
- 跨 agent 冲突进入队列，由所有者裁决而非机器自动取胜
- 单 SQLite 文件、零外部服务、零 API key，可在手机 Termux 运行

## 适用场景

- 多个 agent 或客户端协作同一项目但没有共享仓库时同步事实与决策
- 聊天中做出的决策需要沉淀到可追溯的记录
- 长期项目中避免不同会话反复重新决定已定事项

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L58: In technical words: MIRSAD is a **shared memory server for AI agents**,
> L93: - **Zero LLM in the write path** — deterministic storage on a single
> L230:     A["AI agents<br/>Claude - ChatGPT - any MCP client"] -->|"remember_fact - record_decision"| S["MIRSAD MCP serv

## 星数曲线

```mermaid
xychart-beta
    title "amkkoussay/Mirsad 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 28 --> 35
    line [29, 32, 33, 34, 34]
```

2026-12-21 29 → 2026-12-31 34（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1cb38231670b` · [字段定义](../../DATASET.md)*
