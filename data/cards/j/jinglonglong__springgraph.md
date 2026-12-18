# jinglonglong/springgraph

⭐ 11 · TypeScript · MIT · 推送 2026-06-26 · [GitHub](https://github.com/jinglonglong/springgraph) · [官网](https://jinglonglong.github.io/springgraph/) · 个人维护 · 中文 README

**为 Spring Cloud 项目建代码知识图谱并经 MCP 供 AI 编码代理查询**

面向 Spring Boot / Spring Cloud 项目的本地代码知识图谱与 MCP 服务器：解析 @RestController、@FeignClient、@Autowired、MyBatis XML、SQL 与表关系，构建 Endpoint → Service → Mapper → SQL → Table 调用链图谱，通过 4 个 spring_* MCP 工具供 AI Agent 查询，并提供基于 Cytoscape.js 的 Web UI 可视化与调用链下钻。100% 本地运行，无需 API key。仅适用于使用 Spring MVC、Feign、MyBatis 的 Java 项目，非 Java 项目不支持。作者注明基于 colbymchenry/codegraph 二次开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 个 Spring 专属 MCP 工具（find_entry/trace_flow/assets_overview/method_impact）
- 解析 Controller/Feign/Mapper/MyBatis XML/SQL/表关系的语义图谱
- 一键接入 Claude Code、Cursor、Codex CLI、opencode 等 8 种 Agent
- 100% 本地运行，代码不出机器，无需 API key

## 适用场景

- 维护大型 Spring Cloud 老项目时让 AI 直接回答调用链问题
- 改接口前让 AI 分析影响面与关联 SQL
- 新成员通过 Web UI 和 Agent 快速理解项目架构

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L20: > **Springgraph 是一个专为 Spring Boot / Spring Cloud 项目设计的本地代码知识图谱与 MCP 工具。**
> L278: Springgraph 通过 `springgraph install` 一条命令,自动检测并接入以下所有主流 AI Agent:
> L341: |`springgraph serve --mcp`|启动 MCP 服务器|

## 星数曲线

```mermaid
xychart-beta
    title "jinglonglong/springgraph 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-17", "2026-12-18"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-07 10 → 2026-12-18 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e61270943a58` · [字段定义](../../DATASET.md)*
