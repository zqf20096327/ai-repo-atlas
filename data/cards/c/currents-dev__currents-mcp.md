# currents-dev/currents-mcp

⭐ 22 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/currents-dev/currents-mcp) · [官网](https://currents.dev) · 组织维护

**将 CI 测试数据接入 AI 编码代理的 MCP 服务器**

Currents 平台的 MCP 服务器，把 Cursor、Claude Code 等 AI 编码客户端连接到 Currents 仪表盘，提供约 50 个工具：查询 CI 测试运行、规格文件与单条测试结果，读取错误趋势与性能指标，管理隔离规则、webhook、Slack 通知、Jira 工单及项目设置，并收集截图/视频/trace 等证据。附带三个多步骤工作流技能（以 MCP resource 或磁盘目录分发）。支持本地 stdio 与托管 HTTP 两种传输，需 Currents API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 50 个 MCP 工具，覆盖运行查询、失败上下文、证据收集与项目设置管理
- currents-get-context 返回失败测试的错误、步骤与文件供代理定位问题
- 3 个 agent skills 以 MCP resource 或磁盘目录两种方式分发
- 支持本地 stdio、托管 HTTP 端点与 Docker 自托管 HTTP 服务

## 适用场景

- 让 AI 编码代理基于真实 CI 测试输出修复失败测试
- 在编辑器内诊断 flaky 测试并查看错误趋势
- 代理创建可分享的测试结果链接或 trace 证据页

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Give your AI coding agents full visibility into your CI test results. The Currents MCP Server connects tools like Cu
> L14: ## Tools

## 星数曲线

```mermaid
xychart-beta
    title "currents-dev/currents-mcp 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-27 22 → 2026-12-26 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5f086cc05dbd` · [字段定义](../../DATASET.md)*
