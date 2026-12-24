# spring-ai-community/spring-ai-playground

⭐ 151 · Java · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/spring-ai-community/spring-ai-playground) · [官网](https://spring-ai-community.github.io/spring-ai-playground/) · 组织维护

**本地 MCP 工具安全执行层：构建、审核、托管并监控 agent 工具**

基于 Spring AI 的跨平台桌面应用，将 MCP 工具的构建与运行放入本地安全流程：工具编写后须经测试通过才可上线（no pass, no run），外部 MCP 服务器经代理做风险评分、扫描与指纹记录，变更的工具默认扣留等待人工批准。内置 MCP 服务器、Agentic Chat（含可检视的 RAG 流水线）、247 个默认工具、14 个可观测性仪表盘与审计轨迹，可将工具打包为独立 MCP 服务器部署到本地或远程 Docker。提供 Windows/macOS/Linux 安装包，无需 Java 或 Spring 知识。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工具测试通过后才可被 agent 调用，并按 L0-L5 标注风险等级
- 外部 MCP 服务器经单一 /mcp 代理：风险评分、隐藏指令扫描、变更扣留待批准
- 247 个默认工具与 61 个预设外部 MCP 服务器目录
- 14 个内置仪表盘记录每次调用，可经 OpenTelemetry 输出到 Grafana

## 适用场景

- 在让 AI 运行工具前集中审核与批准每次发布、删除与暴露变更
- 用 JavaScript 编写 MCP 工具并测试后发布为可复用的 MCP 服务器
- 为团队提供带调用记录、成本与延迟审计的本地工具集
- 作为 Spring AI 框架的端到端参考实现进行学习

## 场景标签

`LLM 可观测性` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L3: **Safe Local Execution Layer for AI Agent Tools**
> L5: A desktop app that runs on your machine. Connect your AI once over MCP: it builds tools here and reaches other MCP s
> L21: You do not need to know Java or Spring. If you can install a desktop app and write a small JavaScript function, you

## 星数曲线

```mermaid
xychart-beta
    title "spring-ai-community/spring-ai-playground 星数(近 5 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-12-13", "2026-12-22", "2026-12-24"]
    y-axis "stars" 145 --> 152
    line [146, 147, 149, 150, 151]
```

2026-11-17 146 → 2026-12-24 151（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `15a0d26643d4` · [字段定义](../../DATASET.md)*
