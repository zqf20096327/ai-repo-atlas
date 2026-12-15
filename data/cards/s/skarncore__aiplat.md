# skarncore/aiplat

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/skarncore/aiplat) · 个人维护

**为 AI 编码代理提供代码图谱、记忆与任务管理的本地平台**

面向 AI 代理开发的本地平台，提供四类能力：语言无关的代码图谱（符号、调用、依赖、trace）、带 provenance 与过期机制的记忆存储、含计划与步骤的任务状态管理、以及用于会话交接的 context pack。通过 MCP 接口向 OpenCode 暴露最多 23 个工具。支持 Python、TypeScript/JavaScript、Java、Kotlin 与 polyglot 索引，其余语言不支持。状态存于 SQLite，包内提供 CLI；Java 分析需 classpath 与 JDK 17+，Python 采用静态 AST 解析不执行代码导入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 接口提供最多 23 个工具接入 OpenCode（stdio，按项目配置）
- 代码图谱：符号、callers/callees、trace，支持安全增量重索引
- 长期记忆带 provenance、status（hypothesis/confirmed/stale）与 supersede 机制
- context pack 与 hybrid 压缩，README 附内部测量数据

## 适用场景

- 为 OpenCode 等编码代理提供项目代码索引与符号查询
- 在代理会话间沉淀带来源的项目决策记忆
- 管理多步骤任务的状态、检查点与结果历史

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Локальная платформа для разработки с AI-агентами: оркестрация многоэтапных задач,
> L78: |MCP-интерфейс для OpenCode (stdio, до 23 инструментов, профиль по проекту)|готово|
> L101: Интеграция с OpenCode (MCP, правила, агенты, плагин) — в

## 星数曲线

```mermaid
xychart-beta
    title "skarncore/aiplat 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-15"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-15 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `1b6cea4c9eef` · [字段定义](../../DATASET.md)*
