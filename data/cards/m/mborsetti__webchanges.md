# mborsetti/webchanges

⭐ 52 · Python · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/mborsetti/webchanges) · [官网](https://pypi.org/project/webchanges/) · 个人维护

**匿名监测网页/文件/命令变化并用 AI 生成摘要通知**

webchanges 是一个在本地运行的变更检测工具：监测网页（必要时用真实浏览器）、API、本地文件与命令输出，提供 30 多个过滤器，以 HTML 并排逐词对比展示差异，并支持生成式 AI 变更摘要（BETA，需 Google Cloud AI Studio 的免费 API key）。通知渠道包括 email、Telegram、Discord、ntfy、webhook 等；支持抑制瞬时误报与重复错误只报一次；可用 Python hooks 扩展，通过 cron/任务计划程序/launchd 定时运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 监测网页（真实浏览器）、API、本地文件与命令输出
- 30+ 过滤器与逐词/并排差异对比展示
- AI 变更摘要（BETA，Google AI Studio API key）
- 多渠道通知（email/Telegram/Discord/ntfy/webhook）

## 适用场景

- 监测网页或 API 内容变化并即时收到通知
- 定时检测本地文件或命令输出的变动
- 用 AI 摘要快速了解变更内容
- 匿名监测不需要注册账号的场景

## 场景标签

`网页抓取` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **webchanges** *anonymously* checks web content (including images) and commands for changes, delivering instant
> L19: - **Read changes at a glance** in formatted HTML, side by side, word by word, as `AI summaries
> L33: For Generative AI summaries (BETA), you need a free `API Key from Google Cloud AI Studio

## 星数曲线

```mermaid
xychart-beta
    title "mborsetti/webchanges 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-19", "2026-11-27", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 49 --> 54
    line [50, 51, 52, 53, 52, 52]
```

2026-11-08 50 → 2026-12-08 52（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `18b2ea23d6d1` · [字段定义](../../DATASET.md)*
