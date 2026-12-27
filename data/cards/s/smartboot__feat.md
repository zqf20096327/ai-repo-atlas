# smartboot/feat

⭐ 68 · Java · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/smartboot/feat) · [官网](https://smartboot.tech/feat/) · 组织维护 · 中文 README

**为 Java 开发者提供内嵌 AI 集成的轻量级 Web 服务框架**

一个分层结构的 Java 基础框架，分为 Core、AI、Cloud 三层：Core 基于 smart-socket AIO 提供 HTTP/1.0、HTTP/1.1、HTTP/2、WebSocket 与 SSE 支持；AI 层提供模型集成、工具调用、Agent 与 MCP；Cloud 层通过编译期生成路由与 Bean 装配避免运行时注解扫描。三层可独立使用，Quick Start 要求 JDK 8+ 与 Maven 3.6+，以 Maven 依赖方式引入。Core 与 AI 采用 Apache 2.0，Cloud 采用赞助制商业许可。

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

- 三层架构：Core（HTTP/网络）、AI（模型/Agent/MCP）、Cloud（编译期装配），依赖方向 Core→AI→Cloud
- 基于 smart-socket AIO，支持 HTTP/1.0、HTTP/1.1、HTTP/2、WebSocket 与 SSE
- Cloud 层编译期生成路由与 Bean 装配，避免该路径的运行时注解扫描
- 提供 AI coding guide 与 llms.txt 资源

## 适用场景

- 用 Java 构建轻量级 HTTP 服务，无需 Servlet 容器
- 在 Java 应用中接入模型、工具调用与 MCP
- 需要编译期路由生成与 Bean 装配的应用开发

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A lightweight Java foundation for HTTP services and AI-native applications.
> L22: - **AI** — Model integration, tool calling, agents and MCP for Java applications.

## 星数曲线

```mermaid
xychart-beta
    title "smartboot/feat 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-15", "2026-12-21", "2026-12-27"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 68, 68]
```

2026-11-28 67 → 2026-12-27 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d56c3543217d` · [字段定义](../../DATASET.md)*
