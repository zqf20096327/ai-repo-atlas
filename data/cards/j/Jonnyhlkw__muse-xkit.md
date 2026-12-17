# Jonnyhlkw/muse-xkit

⭐ 382 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Jonnyhlkw/muse-xkit) · 个人维护 · 中文 README

**给 AI Agent 免登录免 Key 读 X 的零依赖 Python 工具包**

面向 AI Agent 的只读 X 访问工具集：读帖/评论、扒时间线、多语言搜索、趋势榜、涨速跟踪等 15 条 CLI 命令，并打包成 Muse 技能（SKILL.md）与 15 工具的 stdio MCP server。每条能力挂在多通道回退链上（FxEmbed、Nitter 公开实例、本地 SearXNG、Exa、RSSHub 等），通道故障自动切换，status 命令探活全部通道。仅依赖 Python 3.8+ 标准库与 curl，无需 API 密钥和账号 cookie；Tor 与各搜索腿均可选配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 条 CLI 命令 + MCP server 15 个工具（Claude Code/Codex/Cursor 接入示例）
- 每条能力多通道回退链，通道故障自动切换，status 一键探活
- 零依赖：Python 3 标准库 + curl，免 X API 密钥与 cookie
- 可选通道：SearXNG 自托管、Tor 直连腿、Exa 语义索引、Grok x_search 兜底

## 适用场景

- 让 Agent 读 X 帖子全文、评论和账号时间线
- 多语言关键词搜索 X 并按来源通道合并去重
- 跟踪关键词涨速与趋势榜做持续监测
- 不用付费 X API 搭建只读数据获取脚本

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L8: 让你的 AI Agent 免费读 X：不用 X API 密钥、不用账号 cookie。读帖全文、看评论、扒账号时间线、关键词搜索，一条命令一个入口；每条能力背后是多通道回退链（FxEmbed、Nitter 公开实例、本地 SearX
> L44: muse-xkit 是给 Muse 用的技能包（Muse 实测可用），其他支持技能目录的 Agent 框架同样可按 SKILL.md 使用。脚本文件名为 `scripts/xkit.py`，命令名仍是 xkit。
> L86: `mcp/server.py` 是零依赖 stdio MCP server（Python 标准库手写 JSON-RPC，不用 pip 装 mcp 包），把十五条命令包成 `xkit_read` / `xkit_search` / 

## 星数曲线

```mermaid
xychart-beta
    title "Jonnyhlkw/muse-xkit 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 69 --> 410
    line [97, 290, 329, 346, 377, 382]
```

2026-12-12 97 → 2026-12-17 382（+285）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5bbe6d3895ce` · [字段定义](../../DATASET.md)*
