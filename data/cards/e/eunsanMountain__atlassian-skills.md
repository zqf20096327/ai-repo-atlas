# eunsanMountain/atlassian-skills

⭐ 28 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/eunsanMountain/atlassian-skills) · [官网](https://pypi.org/project/atlassian-skills/) · 个人维护

**面向 LLM agent 的 Atlassian Server/DC 令牌高效 CLI 工具**

将 mcp-atlassian 的 Jira、Confluence、Bitbucket Server/DC 操作重新实现为命令行工具，面向在 Atlassian 环境中工作的 LLM agent。宣称以紧凑输出替代 MCP 协议的 JSON 响应以降低令牌消耗，提供 Confluence XHTML 与 Markdown 的无损往返转换及 cfxmark 源绑定校验。通过 atls setup 交互向导一次配置 Claude Code、Codex、GitHub Copilot 三个 agent 的 URL、令牌与 Skill，令牌存于操作系统 keyring，附带 TTY 保护防止令牌经 agent 泄漏。不支持 Bamboo。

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

- 以 CLI 替代 MCP 协议访问 Jira/Confluence/Bitbucket Server/DC，宣称端到端工作流 91% 令牌削减
- Confluence XHTML↔Markdown 无损往返与源绑定 cfxmark 证明机制
- atls setup 单次向导配置 Claude Code、Codex、GitHub Copilot 三个 agent
- 令牌存于 OS keyring，支持环境变量与 1Password/pass/Bitwarden 命令 provider

## 适用场景

- 在 Atlassian Server/DC 环境中让 AI agent 查询和更新 Jira 工单
- 通过 agent 编辑 Confluence 页面而不破坏原有标记内容
- 用 CLI 管理 Bitbucket Server 的 PR、评论与构建状态

## 场景标签

 · 领域:开发者工具/LLM agent 基础设施

## 证据(README 行号)

> L10: A token-efficient CLI that brings mcp-atlassian functionality to the command line — optimized for LLM agent workflo
> L16: First-class integration with **Claude Code**, **Codex**, and **GitHub Copilot**. A single `atls setup` wizard confi

## 星数曲线

```mermaid
xychart-beta
    title "eunsanMountain/atlassian-skills 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-18", "2026-12-24"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-25 27 → 2026-12-24 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bcf8c8e3dea5` · [字段定义](../../DATASET.md)*
