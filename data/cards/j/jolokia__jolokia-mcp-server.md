# jolokia/jolokia-mcp-server

⭐ 18 · Java · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/jolokia/jolokia-mcp-server) · [官网](https://jolokia.org/mcp.html) · 组织维护

**让 LLM 通过 MCP 管理 Java 应用的 JMX 服务器**

Jolokia 的 MCP 服务器实现。Jolokia 本身是 Java 应用的 JMX-HTTP 桥接；本服务器将 JMX 操作封装为 MCP 工具，使接入 MCP host 的 LLM 能够列出 MBean、读写属性、执行操作。提供两种发行形态：独立 MCP Server（stdio 或 HTTP 传输，经 Jolokia 端点连接目标 JVM）与 JVM Agent 版（以 -javaagent 附加到应用，直接开放 MCP HTTP 端口）。共提供 6 个工具，可通过下载 jar、JBang 或 Docker/Podman 容器运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个 MCP 工具：列出 MBean、列出/读写属性、执行 MBean 操作
- 两种发行形态：独立 MCP Server 与 JVM Agent 嵌入式版本
- 支持 stdio 与 HTTP 两种传输方式，提供 Docker/Podman 容器镜像
- 多平台容器镜像构建与 Maven Central 发布

## 适用场景

- 让 MCP host 中的 LLM 查看和管理 Java 应用的 MBean
- 以 javaagent 方式将运行中的 Java 应用直接变为 MCP Server
- 通过对话式界面执行 JMX 运维操作

## 场景标签

 · 领域:LLM 工具集成/Java 运维

## 证据(README 行号)

> L8: MCP server for Jolokia, a JMX-HTTP bridge for Java applications. This MCP server enables an LLM to manage a Java app
> L21: The Standalone MCP Server acts as a conventional MCP server; it is registered to the MCP host with either stdio or 
> L30: With this distribution, you simply attach the MCP Server's JVM Agent to your application instead of the standard Jo

## 星数曲线

```mermaid
xychart-beta
    title "jolokia/jolokia-mcp-server 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-26 18 → 2026-12-25 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c32702f8e2a4` · [字段定义](../../DATASET.md)*
