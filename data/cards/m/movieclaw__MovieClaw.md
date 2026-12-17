# movieclaw/MovieClaw

⭐ 274 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/movieclaw/MovieClaw) · [官网](https://movieclaw.io) · 组织维护 · 中文 README

**自托管 AI 媒体服务器：一个容器替代整套媒体工具栈**

自托管的家庭媒体服务器，用单个容器集成播放与海报墙、订阅自动下载、索引器、字幕（含 PGS 转 SRT 与 AI 翻译）、元数据刮削（TMDB 与豆瓣双源）、成员权限管理。内置自主 AI agent，可通过微信/Telegram/Discord 等聊天渠道下达任务，需在设置中接入 OpenAI 兼容端点，跳过则其余功能仍可用。发布名解析用蒸馏的小型 NER 模型在 CPU 上运行。所有功能经 mclaw CLI 与 MCP 暴露给外部 agent。个人与家庭使用免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单容器整合播放、订阅下载、索引、字幕、成员管理
- 内置 AI agent，支持 Markdown 技能文件热加载
- 蒸馏 NER 模型解析发布名，约 3ms/条（纯 CPU）
- 全部功能经 MCP 与 mclaw CLI 开放给外部 agent

## 适用场景

- 在 NAS 上自托管家庭影音库并自动追番下载
- 让 AI agent 通过微信聊天订阅和管理影片
- 为缺失字幕的影片生成并翻译 SRT
- 多成员家庭分开管理观看进度与权限

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L1: MovieClaw: the next-gen AI media server
> L87: MovieClaw puts an autonomous, general-purpose AI agent inside your media server.
> L102: endpoint). Skip it and everything else still works. Teach it "skills" in plain Markdown:

## 星数曲线

```mermaid
xychart-beta
    title "movieclaw/MovieClaw 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 208 --> 280
    line [214, 227, 229, 234, 235, 239, 241, 247, 249, 253, 256, 257, 262, 263, 265, 267, 268, 269, 272, 273, 272, 274, 274]
```

2026-11-18 214 → 2026-12-17 274（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b560848bdab3` · [字段定义](../../DATASET.md)*
