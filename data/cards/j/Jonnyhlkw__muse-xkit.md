# Jonnyhlkw/muse-xkit

⭐ 932 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Jonnyhlkw/muse-xkit) · 个人维护 · 中文 README

**给 AI Agent 免登录免费读取 X 内容的 Python CLI 技能包**

一个面向 AI Agent（内置 Muse 技能形态与 MCP server）的 X 数据读取工具集：提供 16 条 CLI 命令，覆盖读帖、读评论、扒时间线、多语言搜索、趋势榜、中文平台热榜、媒体下载与涨速跟踪。每条能力挂在多通道回退链上（FxEmbed、Nitter、本地 SearXNG、Exa、RSSHub、浏览器兜底），通道故障自动切换，status 命令探测全部通道。全部命令支持统一 JSON 信封输出，权限声明逐项对应代码。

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

- 16 条命令均支持 --json 统一信封输出，失败时仍返回可解析 JSON
- 多通道回退链：FxEmbed/Nitter/SearXNG/DDG/Startpage/Tavily/You/Exa 等七腿并行合并搜索
- Python 3 标准库零依赖运行，不需要 X API Key 或账号 cookie
- status 命令一键探测全部通道健康状态，MCP 形态提供 16 个工具

## 适用场景

- 让 AI Agent 读取 X 帖子全文、评论与账号时间线
- 用中英日韩西等语言搜索 X 上的关键词讨论
- 跟踪 X 趋势榜与中文平台热榜做选题监控
- 通过定时任务跟踪关键词帖子量涨速

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L12: 让你的 AI Agent 免费读 X：不用 X API 密钥、不用账号 cookie。读帖全文、看评论、扒账号时间线、关键词搜索，一条命令一个入口；每条能力背后是多通道回退链（FxEmbed、Nitter 公开实例、本地 Sear
> L14: **English summary:** xkit gives an AI agent free, read-only access to X (Twitter) without an X API key and without 
> L50: xkit 是本地运行的 Python 标准库脚本（+ 零依赖 MCP server），不装守护进程、不开监听端口、不需要 X 账号 cookie 或 X API Key。下面是它实际用到的权限面，逐项对应代码，没有声明之外的访问：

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `123f39b83eb4` · [字段定义](../../DATASET.md)*
