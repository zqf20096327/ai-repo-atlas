# Jonnyhlkw/muse-xkit

⭐ 377 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Jonnyhlkw/muse-xkit) · 个人维护 · 中文 README

**给 AI Agent 免登录免费读取 X 的 Python 工具包**

以 CLI 与 MCP server 两种形态提供对 X（Twitter）的只读访问：读帖、评论、时间线、账号搜索、趋势榜、关键词涨速跟踪、媒体下载等 15 条命令，不使用 X API 密钥或账号 cookie。每条能力挂多条公开通道组成的回退链（FxEmbed、Nitter 公开实例、本地 SearXNG、Exa 托管 MCP、RSSHub、浏览器兜底等），通道失效自动落下一条。仅依赖 Python 3.8+ 与 curl，零 pip 依赖；安装方式为 pip install . 或 git clone。定位为 Muse 技能包，其他支持技能目录或 MCP 的 Agent 框架亦可使用。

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

- 15 条命令通过多通道回退链访问 X，status 命令一键探测全部通道
- 零依赖：Python 3 标准库实现，附 stdio MCP server（15 个工具）
- 五语搜索（中/英/日/韩/西）与中文专项查询变体
- 只读边界：不登录、不发帖、不使用账号 cookie

## 适用场景

- 让 AI Agent 读取 X 帖子全文与评论
- 跟踪 X 关键词趋势与热度变化
- 中文环境下搜索 X 上的相关讨论

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L8: 让你的 AI Agent 免费读 X：不用 X API 密钥、不用账号 cookie。读帖全文、看评论、扒账号时间线、关键词搜索，一条命令一个入口；每条能力背后是多通道回退链（FxEmbed、Nitter 公开实例、本地 SearX
> L44: muse-xkit 是给 Muse 用的技能包（Muse 实测可用），其他支持技能目录的 Agent 框架同样可按 SKILL.md 使用。脚本文件名为 `scripts/xkit.py`，命令名仍是 xkit。
> L83: `mcp/server.py` 是零依赖 stdio MCP server（Python 标准库手写 JSON-RPC，不用 pip 装 mcp 包），把十五条命令包成 `xkit_read` / `xkit_search` / 

## 星数曲线

```mermaid
xychart-beta
    title "Jonnyhlkw/muse-xkit 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 69 --> 405
    line [97, 290, 329, 346, 377]
```

2026-12-12 97 → 2026-12-16 377（+280）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `0237fb59ca38` · [字段定义](../../DATASET.md)*
