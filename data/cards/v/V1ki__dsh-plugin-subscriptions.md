# V1ki/dsh-plugin-subscriptions

⭐ 661 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/V1ki/dsh-plugin-subscriptions) · 个人维护

**将 ChatGPT/Claude/Grok 等订阅转为 DeepSeek Harness 模型接入源的插件**

面向 DeepSeek Harness（DSH）的 web 插件：让用户以 ChatGPT (Codex)、Claude、Grok (X Premium)、GitHub Copilot、Google Antigravity 五类订阅账号登录，无需 API key 即可把这些模型接入 DSH 会话。支持浏览器 OAuth / GitHub 设备码 / Claude Code 凭据导入三种登录方式，令牌本地存储并自动刷新；提供多账号池与配额感知的故障切换、实时配额显示、26 周用量热力图仪表盘，以及 web_search、x_search、image_generate、video_generate 内置工具。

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

- 五种订阅源接入，零 API key，浏览器 OAuth 登录
- 多账号池与按 provider 的配额感知故障切换
- 内置 Codex web_search、Grok x_search、图像生成与视频生成工具
- 用量仪表盘：26 周 UTC 热力图、按模型/账号筛选

## 适用场景

- 把已订阅的 ChatGPT/Claude/Grok 账号接入 DSH 会话使用
- 多账号轮换以应对单账号配额限制
- 追踪各订阅账号的 token 用量与配额周期

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Use your **ChatGPT (Codex)**, **Claude**, **Grok (X Premium)**, **GitHub Copilot**, and **Google Antigravity** subsc
> L68: ## Providers
> L95: > **DSH compatibility:** Requires DSH `>=0.2.0-rc.2` (DSH `0.1.x` is no longer supported). See Development & DSH co

## 星数曲线

```mermaid
xychart-beta
    title "V1ki/dsh-plugin-subscriptions 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 489 --> 676
    line [504, 574, 584, 594, 599, 603, 605, 608, 618, 620, 622, 628, 629, 630, 632, 633, 640, 642, 644, 646, 656, 658, 659, 661, 661]
```

2026-11-07 504 → 2026-12-07 661（+157）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e97a3da61002` · [字段定义](../../DATASET.md)*
