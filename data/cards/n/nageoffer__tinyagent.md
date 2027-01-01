# nageoffer/tinyagent

⭐ 10 · Java · Apache-2.0 · 推送 2026-07-28 · [GitHub](https://github.com/nageoffer/tinyagent) · [官网](https://nageoffer.com/ai) · 组织维护 · 中文 README

**Java 实现的 ReAct Agent 教学示例项目**

以'比特严选智能客服'为示例场景的 Java 教学项目，演示通过 Chat Completions tools/tool_calls 调用本地工具，覆盖 ReAct 循环、Plan-and-Execute（失败重规划）、多种会话记忆（内存/滑动窗口/摘要压缩/JDBC）、PostgreSQL+pgvector 长期记忆与用户画像提取、Token 预算等上下文工程、Skill 技能机制和主从式多智能体编排。内置订单、物流、退款、知识库等 Mock 工具，配套 nageoffer/ai-handbook 文档。业务数据为 Mock，未暴露 HTTP 接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ReAct 与 Plan-and-Execute 两种 Agent 执行模式，支持失败重规划
- 多种记忆实现：内存/滑动窗口/摘要压缩/JDBC 持久化与 pgvector 长期记忆
- 上下文工程：Token 预算、工具筛选、Observation 折叠、重复与无进展检测
- Skill 用 Markdown+YAML 定义有作用域的工具子集，支持主从式多智能体

## 适用场景

- 学习 Agent 工具调用链路的实现方式
- 参考其记忆管理与上下文工程做法
- 作为 Java 项目接入大模型 Function Calling 的示例

## 场景标签

`Agent 框架` `教程课程` `Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: TinyAgent 是一个用 Java 实现的轻量级 Agent 教学项目。它以“比特严选智能客服”为示例场景，演示大模型如何通过 Chat Completions `tools/tool_calls` 调用本地工具，并逐步扩展到 
> L274: - 当前项目是教学和 demo 项目，内置业务工具返回的是 Mock 数据。

## 星数曲线

```mermaid
xychart-beta
    title "nageoffer/tinyagent 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2fdc3e1a4ec6` · [字段定义](../../DATASET.md)*
