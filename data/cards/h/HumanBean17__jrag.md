# HumanBean17/jrag

⭐ 10 · Python · MIT · 推送 2026-09-23 · [GitHub](https://github.com/HumanBean17/jrag) · 个人维护 · 中文 README

**给 LLM agent 提供 Java 微服务代码结构检索与导航的 CLI 工具**

面向 Java（含 Kotlin）微服务代码库的代码智能层：用 tree-sitter 抽取 AST 构建属性图存于 LadybugDB，搭配 LanceDB 向量索引，提供 CLI 与遗留 MCP server 两种接口供 AI 编码 agent 调用。搜索结合语义向量与结构图遍历（CALLS/IMPLEMENTS/INJECTS 等边），支持跨微服务调用解析、Spring/JAX-RS 角色推断与棕地注解覆盖。本地索引，无服务器与云端往返。通过 pip 安装，Intel Mac 自动降级为仅图检索（BM25）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AST 属性图（LadybugDB）+ 向量检索（LanceDB）混合索引
- 跨微服务 HTTP/异步调用边解析与请求流追踪
- Spring/JAX-RS 角色模型（CONTROLLER/SERVICE 等）驱动的过滤与排序
- 棕地注解（@CodebaseHttpRoute 等）具有最高优先级覆盖推断

## 适用场景

- 让编码 agent 在遗留 Java 微服务代码库中定位与导航代码
- 评估 PR 影响范围：修改某个 DTO 会波及哪些服务
- 追踪一条 REST 请求或 Kafka 消息跨服务的完整调用链

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: A graph-native code intelligence layer for Java microservice estates, surfaced through the **`jrag` CLI** — one comm
> L49: 3. Selects agent hosts (Claude Code, Qwen Code, GigaCode)

## 星数曲线

```mermaid
xychart-beta
    title "HumanBean17/jrag 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d1c39b0113c8` · [字段定义](../../DATASET.md)*
