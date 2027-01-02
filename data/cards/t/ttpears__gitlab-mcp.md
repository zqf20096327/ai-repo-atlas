# ttpears/gitlab-mcp

⭐ 13 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/ttpears/gitlab-mcp) · [官网](https://www.npmjs.com/package/@ttpears/gitlab-mcp-server) · 个人维护

**连接 AI 客户端与 GitLab 的 MCP 服务器，提供搜索/读仓/MR 等工具**

社区维护的 Model Context Protocol 服务器，让 AI 客户端搜索 GitLab 项目/群组/用户/issue/MR、浏览仓库与代码、审阅合并请求及其 CI 结果、创建和更新 issue、汇总团队活动。支持 GitLab.com 与自托管 GitLab，通过 stdio 与 Streamable HTTP 两种方式运行；暴露 72 个工具与 9 个工作流 prompt，支持 GraphQL schema 能力发现、每请求用户凭据（PAT/OAuth）与共享回退 token 两种凭据模式。需 Node.js 22+，独立于 GitLab Inc.，不要求 GitLab Duo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 暴露 72 个工具与 9 个工作流 prompt
- 支持 stdio 与 Streamable HTTP 两种传输方式
- 支持 GitLab.com 与自托管实例，任意 GitLab 版本层级可用
- GraphQL schema 能力发现（get_available_queries/get_type_fields）

## 适用场景

- 在 Claude Code/LibreChat 等客户端中用自然语言检索和审阅 GitLab 仓库与 MR
- 让 AI 客户端协助分诊和更新 issue
- 汇总群组活动与代码评审瓶颈

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: A community Model Context Protocol server that lets AI clients search GitLab, read repositories, review merge reques
> L53: The server exposes **72 tools** and **9 workflow prompts**. The tool reference lists every tool, its input paramete

## 星数曲线

```mermaid
xychart-beta
    title "ttpears/gitlab-mcp 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `49394044aab4` · [字段定义](../../DATASET.md)*
