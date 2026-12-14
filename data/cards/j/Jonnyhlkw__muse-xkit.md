# Jonnyhlkw/muse-xkit

⭐ 346 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Jonnyhlkw/muse-xkit) · 个人维护 · 中文 README

**给 AI Agent 免登录读 X 数据的 CLI 与 MCP 技能包**

面向 AI Agent 的 X（Twitter）只读工具包：提供读帖、读评论、扒时间线、五语关键词搜索、趋势榜、中文平台热榜、批量读取与涨速跟踪等命令，核心机制是多通道回退链（FxEmbed、Nitter 公开实例、本地 SearXNG、Exa MCP、RSSHub、经 Tor 的直连腿），单通道失败自动落下一腿，status 命令一键探测全部通道。仅用 Python 3 标准库加 curl，无需 X API 密钥或账号 cookie，支持作为 Muse 技能或 stdio MCP server 接入 Claude Code、Codex、Cursor。限制：只读不发帖，依赖的免费通道上游可能随时失效。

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

- 多通道回退链（FxEmbed/Nitter/SearXNG/Exa/RSSHub/Tor 直连），通道失效自动切换
- 无需 X API 密钥与账号 cookie，仅依赖 Python 3.8+ 标准库与 curl
- 自带零依赖 stdio MCP server，12 个工具可接入 Claude Code/Codex/Cursor
- 中文专项搜索优化：变体查询、互动数据回填、72 小时优先排序

## 适用场景

- 让 Agent 读取指定 X 帖子全文与评论
- 多语言关键词搜索 X 上的公开讨论
- 跟踪关键词热度涨速与区域趋势榜
- 抓取中文平台热搜榜作为话题素材

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L1: # muse-xkit — free, login-free X toolkit for Muse & AI agents
> L10: **English summary:** xkit gives an AI agent free, read-only access to X (Twitter) without an X API key and without 
> L160: 本仓自带 `SKILL.md`（含 name + description frontmatter），克隆到 Muse 的 `~/workspace/custom-skills/muse-xkit` 即可被识别为技能（Muse 实

## 星数曲线

```mermaid
xychart-beta
    title "Jonnyhlkw/muse-xkit 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 74 --> 352
    line [97, 290, 329]
```

2026-12-12 97 → 2026-12-14 329（+232）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `cb5e75bb6f90` · [字段定义](../../DATASET.md)*
