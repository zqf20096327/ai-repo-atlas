# currents-dev/currents-mcp

⭐ 22 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/currents-dev/currents-mcp) · [官网](https://currents.dev) · 组织维护

**把 CI 测试结果接入 AI 编码代理的 MCP 服务器**

Currents 平台的 MCP 服务器，让 Cursor、Claude 等 AI 编码工具直接读取 Currents 仪表盘中的 CI 测试数据：提供约 50 个工具，覆盖查询运行/测试结果、错误趋势与性能指标、管理隔离规则与 webhook、读取失败上下文与证据（截图/视频/trace），以及 Jira/Slack/Linear 集成操作。另以 MCP resource 形式发布 3 个多步骤工作流技能（修失败测试、收集证据等）。支持本地 stdio 与托管 HTTP 两种接入方式，需 Currents API key。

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

- 约 50 个 MCP 工具覆盖运行查询、失败上下文、证据获取与设置管理
- 3 个 agent 技能（fix-failing-tests / collect-evidence / browser-evidence）以 MCP resource 发布
- 支持本地 stdio 与托管 Streamable HTTP 端点两种传输方式
- 与 Jira、Slack、Linear 的组织集成可通过工具读写

## 适用场景

- 让编码代理基于真实 CI 测试输出定位并修复失败测试
- 在编辑器内查询测试套件的错误趋势与性能指标
- 通过代理创建共享链接或 Jira 工单，分享失败证据

## 场景标签

 · 领域:开发者工具/测试基础设施

## 证据(README 行号)

> L5: Give your AI coding agents full visibility into your CI test results. The Currents MCP Server connects tools like Cu
> L7: - Query runs, spec files, and individual test results from CI
> L12: Install MCP Server

## 星数曲线

```mermaid
xychart-beta
    title "currents-dev/currents-mcp 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-20"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-21 21 → 2026-12-20 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7862cf3e15dc` · [字段定义](../../DATASET.md)*
