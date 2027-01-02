# Jonnyhlkw/muse-xkit

⭐ 904 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Jonnyhlkw/muse-xkit) · 个人维护 · 中文 README

**给 AI Agent 免登录免 Key 读 X 的命令行工具包**

面向 AI Agent 的 X（Twitter）只读工具包，提供 15 条 CLI 命令与 MCP 形态：读帖全文、评论、扒时间线、多语言搜索、趋势榜、热榜、涨速跟踪等。每条能力由多通道回退链支撑（FxEmbed、Nitter 公开实例、本地 SearXNG、Exa 语义索引、RSSHub、浏览器兜底），单通道失效自动落到下一条，status 命令探测全部通道。所有命令支持 --json 统一信封输出，仅依赖 Python 3 标准库，无需 X API Key 与账号 cookie。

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

- 15 条 CLI 命令 + MCP 工具形态，全部支持 --json 统一信封输出
- 多通道回退链（FxEmbed/Nitter/SearXNG/Exa/RSSHub/浏览器兜底），status 一键探测通道健康
- 仅依赖 Python 3 标准库，零依赖、免 X API Key 与账号 cookie
- 搜索支持中/英/日/韩/西五种语言的中文专项多腿合并

## 适用场景

- 让 AI Agent 读取指定 X 帖子的全文与评论
- 通过 Agent 跟踪 X 上的关键词趋势与热度变化
- 无需 API Key 地批量扒取账号时间线与媒体内容

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L9: 让你的 AI Agent 免费读 X：不用 X API 密钥、不用账号 cookie。读帖全文、看评论、扒账号时间线、关键词搜索，一条命令一个入口；每条能力背后是多通道回退链（FxEmbed、Nitter 公开实例、本地 SearX
> L11: **English summary:** xkit gives an AI agent free, read-only access to X (Twitter) without an X API key and without 
> L46: muse-xkit 是给 Muse 用的技能包（Muse 实测可用），其他支持技能目录的 Agent 框架同样可按 SKILL.md 使用。脚本文件名为 `scripts/xkit.py`，命令名仍是 xkit。

## 星数曲线

```mermaid
xychart-beta
    title "Jonnyhlkw/muse-xkit 星数(近 21 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 17 --> 984
    line [97, 290, 329, 346, 377, 382, 480, 518, 559, 574, 606, 624, 651, 671, 686, 723, 769, 856, 876, 904, 904]
```

2026-12-12 97 → 2027-01-02 904（+807）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f80322441c45` · [字段定义](../../DATASET.md)*
