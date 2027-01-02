# vfaraji89/tokalator

⭐ 19 · JavaScript · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/vfaraji89/tokalator) · [官网](https://tokalator.ai) · 个人维护

**为 Claude Code 用户提供上下文与用量监控的 VS Code 工具集**

面向 Claude Code 用户的上下文工程工具集，包含三个部分：VS Code 扩展（Session、Harness、Tokalog 标签页与 Secure Workspace）、Claude Code 插件（GLOSSARY.md/SITE-MAP.md、tokalog 命令与聊天旁实时用量面板）、MCP 服务器与 CLI（终端内 token 计数、预算与用量台账）。另提供 GitHub Action 在任务摘要或 PR 评论中输出用量报告。安装方式包括 VS Code Marketplace、插件市场命令与 pnpm 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- token 计数、上下文预算与 Claude Code 用量/成本追踪
- VS Code 扩展 + Claude Code 插件 + MCP 服务器/CLI 三种形态
- GitHub Action 在 PR 评论或 job summary 中生成用量报告
- Secure Workspace 工作区安全工具

## 适用场景

- 查看 Claude Code 会话的 token、缓存与限额消耗
- 在终端维护 tokalog 用量台账
- CI 中自动生成 Claude Code 用量报告

## 场景标签

 · 领域:AI 编码工具/开发者工具

## 证据(README 行号)

> L5: Context, cache, usage limits, harness cost and usage history for Claude Code.
> L20: |`tokalator-mcp/`|The MCP server and CLI: token counts, budgets, Claude Code usage and the `tokalog` ledger in your

## 星数曲线

```mermaid
xychart-beta
    title "vfaraji89/tokalator 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-22", "2027-01-02"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-04 18 → 2027-01-02 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c4fa591cffad` · [字段定义](../../DATASET.md)*
