# freelancer/phabricator-mcp

⭐ 22 · TypeScript · 推送 2026-11-27 · [GitHub](https://github.com/freelancer/phabricator-mcp) · [官网](https://freelancer.github.io/phabricator-mcp/) · 组织维护

**让 MCP 客户端操作 Phabricator 任务与代码评审的服务器**

封装 Phabricator Conduit API 的 MCP 服务器，使任意 MCP 客户端可操作任务、代码评审、仓库、Wiki、博客、聊天、构建与审计等对象。工具列表通过 conduit.query 按实例能力自动发现并缓存，不支持的 Conduit 方法会被隐藏；配置自动读取 ~/.arcrc 或环境变量，以 npm 包分发，README 给出 Claude Code、Codex、opencode、VS Code、Cursor、GitHub Copilot 六种客户端的接入配置。部分内联评审与事务编辑工具依赖 Freelancer 的 Phabricator 扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 Maniphest、Differential、Diffusion、Harbormaster 等 17 组 Phabricator 工具
- 通过 conduit.query 自动发现实例可用工具并缓存到本地
- 自动读取 ~/.arcrc 配置，或用 PHABRICATOR_URL/PHABRICATOR_API_TOKEN 环境变量
- 以 npm 包 @freelancercom/phabricator-mcp 发布，npx 直接运行

## 适用场景

- 在 Claude Code 里搜索、创建、编辑 Phabricator 任务
- 让 AI 客户端代为提交代码评审内联评论
- 通过对话查询仓库、提交历史与 CI 构建结果

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: An MCP (Model Context Protocol) server that wraps Phabricator's Conduit API, enabling any MCP client to interact wit
> L135: The server hides tools that Phabricator cannot serve, such as the Conpherence tools when Conpherence is not instal

## 星数曲线

```mermaid
xychart-beta
    title "freelancer/phabricator-mcp 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-16", "2026-12-22"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-23 20 → 2026-12-22 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c7eb4da26d89` · [字段定义](../../DATASET.md)*
