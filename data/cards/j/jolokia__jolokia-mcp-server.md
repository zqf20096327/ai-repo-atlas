# jolokia/jolokia-mcp-server

⭐ 18 · Java · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/jolokia/jolokia-mcp-server) · [官网](https://jolokia.org/mcp.html) · 组织维护

**让 LLM 通过 JMX/Jolokia 管理 Java 应用的 MCP 服务器**

Jolokia 的 MCP 服务器实现，Jolokia 是面向 Java 应用的 JMX-HTTP 桥。该服务器把已连接 JVM 的 JMX 能力以 MCP 工具形式暴露给 LLM：列出 MBeans、读写属性、执行操作，共 6 个工具。提供两种发行形态：独立 MCP 服务器（stdio 或 HTTP 传输，通过 Jolokia agent 连接目标应用）与 JVM Agent 形态（直接挂载到应用，开启 MCP HTTP 端口）。基于 Quarkus 构建，支持 jar 下载、JBang 与 Docker/Podman 容器运行。要求目标 Java 应用附带 Jolokia agent。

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

- 6 个 MCP 工具：列出 MBeans、读写属性、执行操作
- 两种发行形态：独立服务器与 JVM Agent 挂载
- 支持 stdio 与 HTTP 两种 MCP 传输方式
- 提供 Docker/Podman 容器镜像与 JBang 运行方式

## 适用场景

- 在 MCP 主机中让 LLM 查看和操作 Java 应用的 MBeans
- 通过对话读写应用属性或触发 JMX 操作
- 将 Java 应用直接变为 MCP 服务器（JVM Agent 形态）

## 场景标签

 · 领域:Java 运维/LLM 工具集成

## 证据(README 行号)

> L8: MCP server for Jolokia, a JMX-HTTP bridge for Java applications. This MCP server enables an LLM to manage a Java app
> L21: The Standalone MCP Server acts as a conventional MCP server; it is registered to the MCP host with either stdio or 
> L44: This MCP server provides 6 tools.

## 星数曲线

```mermaid
xychart-beta
    title "jolokia/jolokia-mcp-server 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-23 18 → 2026-12-22 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7e0a9e378b7f` · [字段定义](../../DATASET.md)*
