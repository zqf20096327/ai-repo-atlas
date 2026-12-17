# boqo-ai/boqo-mcp

⭐ 3 · MIT · 推送 2026-12-14 · [GitHub](https://github.com/boqo-ai/boqo-mcp) · [官网](https://boqo.ai/mcp) · 组织维护

**boqo 社媒 AI agent 的官方 MCP 集成，接入各 agent 客户端**

该仓库是 boqo 社交媒体 AI agent 的官方 MCP 集成：提供远程 MCP 服务器地址（Streamable HTTP，支持 OAuth 登录或 API key）、一份指导 agent 使用 boqo 工具的 SKILL.md 技能，以及 Claude Code 插件市场一键安装。用户通过 Claude、ChatGPT、Cursor、VS Code、Codex、Gemini CLI 等 MCP 客户端连接后，可用自然语言查找视频、生成带字幕竖版剪辑、监播直播切片并排期/自动发布到 TikTok、Instagram、YouTube。发布功能需付费计划，操作按 credits 计费，可设每日上限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 远程 MCP 服务器支持 Streamable HTTP、OAuth 与 API key 三种接入方式
- 提供 SKILL.md agent 技能，供读取 Agent Skills 的 harness 使用
- 暴露 50+ 工具：找视频、剪辑、直播监播切片、排期发布、数据分析、工作区管理
- 支持每日 credit 上限与连接随时撤销的安全机制

## 适用场景

- 让 agent 从长视频/播客生成带字幕竖版剪辑
- 为 TikTok、Instagram、YouTube 排期或自动发帖
- 直播时实时捕捉精彩瞬间并切片发布
- 查询账号 credit 余额与发帖表现数据

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: This repository is boqo's official MCP integration. It works with **any agent harness that speaks MCP**: Claude, Cla
> L7: - the remote MCP server's address, `https://mcp.boqo.ai/mcp` (Streamable HTTP, OAuth sign-in);
> L8: - an agent skill, `skills/boqo/SKILL.md`, that tells the agent how to use boqo's tools well;

## 星数曲线

```mermaid
xychart-beta
    title "boqo-ai/boqo-mcp 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `addcba3e1045` · [字段定义](../../DATASET.md)*
