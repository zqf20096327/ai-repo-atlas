# Jonnyhlkw/muse-xkit

⭐ 876 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Jonnyhlkw/muse-xkit) · 个人维护 · 中文 README

**让 AI Agent 免登录免费读取 X 数据的 CLI/MCP 工具包**

面向 AI Agent 的只读 X 工具包，覆盖读帖、评论、时间线抓取、多语言搜索、趋势榜、中文平台热榜等十五条命令，每条能力建立在多通道回退链上（FxEmbed、Nitter 公开实例、本地 SearXNG、Exa、RSSHub、浏览器兜底）。零外部依赖，仅用 Python 3 标准库；所有命令支持 --json 结构化输出，并提供 stdio MCP server（15 个工具）供 Claude Code/Codex/Cursor 接入。维护者称 PyPI 发布待账号，当前以 git clone 安装。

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

- 无 X API 密钥、无账号 cookie 的只读访问
- 每条命令带多通道回退链与 status 健康探针
- 十五命令统一 --json 信封输出（v3.0）
- 零依赖 stdio MCP server，15 个工具可接入主流 coding agent

## 适用场景

- 让 Agent 读指定 X 帖子与评论
- 跟踪关键词涨速与 X 趋势榜
- 抓取账号时间线与媒体内容

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L8: 让你的 AI Agent 免费读 X：不用 X API 密钥、不用账号 cookie。读帖全文、看评论、扒账号时间线、关键词搜索，一条命令一个入口；每条能力背后是多通道回退链（FxEmbed、Nitter 公开实例、本地 SearX
> L45: muse-xkit 是给 Muse 用的技能包（Muse 实测可用），其他支持技能目录的 Agent 框架同样可按 SKILL.md 使用。脚本文件名为 `scripts/xkit.py`，命令名仍是 xkit。
> L90: `mcp/server.py` 是零依赖 stdio MCP server（Python 标准库手写 JSON-RPC，不用 pip 装 mcp 包），把十五条命令包成 `xkit_read` / `xkit_search` / 

## 星数曲线

```mermaid
xychart-beta
    title "Jonnyhlkw/muse-xkit 星数(近 19 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 20 --> 953
    line [97, 290, 329, 346, 377, 382, 480, 518, 559, 574, 606, 624, 651, 671, 686, 723, 769, 856, 876]
```

2026-12-12 97 → 2026-12-31 876（+779）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8f4a0a6b6d9f` · [字段定义](../../DATASET.md)*
