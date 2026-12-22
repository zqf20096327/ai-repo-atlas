# smartboot/feat

⭐ 68 · Java · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/smartboot/feat) · [官网](https://smartboot.tech/feat/) · 组织维护 · 中文 README

**面向 Java 开发者与 AI 应用的轻量 HTTP/AI/云一体框架**

一个 Java 全栈框架，分 Core/AI/Cloud 三层，依赖方向 Core→AI→Cloud，各层可独立使用或组合。Core 基于 smart-socket AIO 提供 HTTP/1.0、HTTP/1.1、HTTP/2、WebSocket 与 SSE；AI 层提供模型集成、工具调用、Agent 与 MCP 接入；Cloud 层通过注解在编译期生成路由与 bean 装配，避免运行时注解扫描。运行需 JDK 8+ 与 Maven 3.6+，无 Servlet 容器依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Core 层支持 HTTP/1.0、HTTP/1.1、HTTP/2、WebSocket 与 SSE
- AI 层提供模型集成、工具调用、Agent 与 MCP
- Cloud 层编译期生成路由与 bean 装配，避免运行时注解扫描
- 提供 AI coding guide 与 llms.txt 资源

## 适用场景

- 用 Java 构建轻量 HTTP 服务与 Web 应用
- 在 Java 应用中接入大模型、工具调用与 Agent
- 构建云原生/响应式异步服务

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A lightweight Java foundation for HTTP services and AI-native applications.
> L22: - **AI** — Model integration, tool calling, agents and MCP for Java applications.
> L23: - **Cloud** — Annotation-based application development with compile-time generated routes and regular bean wiring, 

## 星数曲线

```mermaid
xychart-beta
    title "smartboot/feat 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-15", "2026-12-21", "2026-12-22"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 68, 68]
```

2026-11-23 67 → 2026-12-22 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `51f3ca5362a1` · [字段定义](../../DATASET.md)*
