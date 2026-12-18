# Jonnyhlkw/muse-xkit

⭐ 480 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Jonnyhlkw/muse-xkit) · 个人维护 · 中文 README

**给 AI Agent 免费只读访问 X 的零依赖 CLI 技能包**

以 Python 标准库实现的 X（Twitter）只读工具包，提供 15 条 CLI 命令：读帖、读评论、扒时间线、多语言搜索、趋势榜、中文平台热榜、媒体下载、批量读帖等；每条能力背后是多通道回退链（FxEmbed、Nitter 公开实例、本地 SearXNG、Exa、RSSHub、浏览器兜底），通道失败自动落下一条，status 命令一键探测全部通道。同时提供 stdio MCP server 形态（15 个工具），可接入 Claude Code/Codex/Cursor；可作为 Muse 等支持技能目录的 Agent 框架的技能包安装。运行要求 Python 3.8+ 与 curl，Tor/SearXNG 等为可选通道。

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

- 15 条 CLI 命令覆盖读帖、评论、时间线、搜索、趋势、热榜
- 多通道回退链架构，status 命令输出通道健康矩阵
- 零依赖 stdio MCP server，提供 15 个 MCP 工具
- 中文专项搜索（变体查询、互动数据回填、72 小时优先排序）

## 适用场景

- 让 AI Agent 无 API Key 地读取 X 帖子与评论
- 跟踪 X 上关键词热度与涨速变化
- 抓取账号时间线与媒体内容做分析
- 查看微博/知乎/B站等中文平台热榜

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L8: 让你的 AI Agent 免费读 X：不用 X API 密钥、不用账号 cookie。读帖全文、看评论、扒账号时间线、关键词搜索，一条命令一个入口；每条能力背后是多通道回退链（FxEmbed、Nitter 公开实例、本地 SearX
> L10: **English summary:** xkit gives an AI agent free, read-only access to X (Twitter) without an X API key and without 
> L88: `mcp/server.py` 是零依赖 stdio MCP server（Python 标准库手写 JSON-RPC，不用 pip 装 mcp 包），把十五条命令包成 `xkit_read` / `xkit_search` / 

## 星数曲线

```mermaid
xychart-beta
    title "Jonnyhlkw/muse-xkit 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 59 --> 518
    line [97, 290, 329, 346, 377, 382, 480]
```

2026-12-12 97 → 2026-12-18 480（+383）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9aabf3891061` · [字段定义](../../DATASET.md)*
