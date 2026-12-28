# currents-dev/currents-mcp

⭐ 22 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/currents-dev/currents-mcp) · [官网](https://currents.dev) · 组织维护

**让 AI 编码代理读取 Currents CI 测试结果的 MCP 服务器**

以 MCP 服务器形式实现的桥接层，把 Currents 测试平台的运行、spec、测试结果、错误聚合、证据产物等数据暴露给 Cursor、Claude、Copilot 等 AI 编码工具。提供 50+ 个 MCP 工具，覆盖查询测试结果、管理隔离规则、Jira/Slack 集成、创建分享链接等操作，并附带 3 个 agent 技能指导修复失败测试等流程。需 Currents API key，支持本地 stdio 与托管 HTTP 两种传输方式。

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

- 50+ MCP 工具查询 CI 测试运行、错误趋势与性能指标
- 以 MCP resource 发布 3 个 agent 技能（修复失败测试、收集证据等）
- 支持本地 stdio 与托管 Streamable HTTP 两种接入方式
- 可管理隔离规则、webhook、Slack/Jira 通知等平台设置

## 适用场景

- 让 AI 代理基于真实测试输出定位并修复 CI 中的失败测试
- 在编辑器内查询测试执行历史与 flaky 测试证据
- 通过代理程序化管理项目的通知与规则配置

## 场景标签

 · 领域:开发者工具/测试基础设施

## 证据(README 行号)

> L5: Give your AI coding agents full visibility into your CI test results. The Currents MCP Server connects tools like Cu
> L12: Install MCP Server
> L14: ## Tools

## 星数曲线

```mermaid
xychart-beta
    title "currents-dev/currents-mcp 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-29 22 → 2026-12-28 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7519c05479a2` · [字段定义](../../DATASET.md)*
