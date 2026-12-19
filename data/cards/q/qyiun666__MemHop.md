# qyiun666/MemHop

⭐ 28 · Go · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/qyiun666/MemHop) · 个人维护 · 中文 README

**给 AI agent 和 LLM 应用提供嵌入式长期记忆数据库**

用纯 Go 编写的嵌入式长期记忆数据库，每个 agent 绑定一个 .meh 文件，无需服务器或后台进程。采用 L0 档案→L1 痕迹→L2 场景→L3 知识→L4 归档→L5 计划的六层架构，检索基于场景、回合、关键词轨道与图查询，不使用嵌入或向量索引；通过 Dream 管线做记忆压缩、巩固与保留期清理。支持多 agent 共享同一文件的隔离域，运行于 Linux/macOS/Windows，仅需一个 OpenAI 兼容 LLM 端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六层认知架构（L0-L5）与 Dream 巩固管线
- 结构化检索：场景、关键词轨道与图查询，无嵌入/向量索引
- 单一追加式 .meh 文件，文件级排他锁保证单实例
- 多 agent 域隔离，同 agent 串行、异 agent 并行

## 适用场景

- 为聊天机器人或 agent 添加跨会话的长期记忆
- 在同一文件中管理多个 agent 的隔离记忆域
- 在不引入向量数据库的前提下做结构化记忆检索

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: MemHop is an **embedded long-term memory database for AI agents and LLM applications**, written in pure Go. It is n
> L22: Built as the brain memory of MeowAgent (coming soon), MemHop works as an embedded organ rather than a standalone se

## 星数曲线

```mermaid
xychart-beta
    title "qyiun666/MemHop 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-28", "2026-12-19"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-20 26 → 2026-12-19 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9fabe1b749cc` · [字段定义](../../DATASET.md)*
