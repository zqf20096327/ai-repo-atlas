# kud/mcp-jenkins

⭐ 21 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/kud/mcp-jenkins) · [官网](https://kud.io/projects/mcp-jenkins) · 个人维护

**让 AI 客户端经 MCP 操作 Jenkins 的服务器**

TypeScript 编写的 Jenkins MCP 服务器，提供 39 个工具，覆盖约 95% 的 Jenkins API，包括任务、构建、节点、视图、队列、插件与系统操作。支持 Basic 与 bearer token 两种认证，可用逗号分隔环境变量同时连接多个 Jenkins 实例；提供逐阶段流水线状态、控制台日志、测试结果与构建产物的读取，以及单屏失败构建诊断。所有请求默认 30 秒超时，可通过环境变量调整，并支持按工具名白/黑名单控制暴露面。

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

- 39 个工具覆盖约 95% 的 Jenkins API
- 支持 Basic 认证与 bearer token 认证
- 经逗号分隔环境变量连接多个 Jenkins 实例
- jenkins_diagnose_build 单屏汇总失败阶段、日志错误行、报告链接与失败测试

## 适用场景

- 在 AI 客户端里触发构建并查看流水线各阶段状态
- 让 AI 读取失败构建的日志并定位出错阶段
- 在对话中管理 Jenkins 节点上下线与队列任务

## 场景标签

 · 领域:开发者工具/CI-CD 集成

## 证据(README 行号)

> L6: **Jenkins MCP server with bearer token authentication support**
> L12: - **39 tools** — covers ~95% of the Jenkins API: jobs, builds, nodes, views, queue, plugins, and system operations
> L17: - **Node management** — list agents, toggle nodes online/offline, and inspect system info without leaving your AI c

## 星数曲线

```mermaid
xychart-beta
    title "kud/mcp-jenkins 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-10", "2026-12-16", "2026-12-22"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-11-23 19 → 2026-12-22 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `45229e905fb3` · [字段定义](../../DATASET.md)*
