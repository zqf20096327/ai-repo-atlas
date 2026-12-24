# V1ki/dsh-plugin-subscriptions

⭐ 685 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/V1ki/dsh-plugin-subscriptions) · 个人维护 · 中文 README

**DSH 插件：将多家订阅账号接入为 LLM 提供方**

面向 DeepSeek Harness 的插件，把 ChatGPT（Codex）、Claude、Grok、GitHub Copilot、Google AI Ultra、Kimi、GLM、Qwen 八种订阅登录为 LLM 提供方，通过 web UI 的 OAuth/设备流授权，无需 API key。提供各提供方故障转移的多账号池、429 等待重试、实时模型目录、用量仪表盘（26 周热力图与配额周期图表），并注册 web_search、x_search、image_generate、video_generate 等内置工具。凭据以 0600 权限存于本地 ~/.dsh。需 DSH >=0.2.0-rc.2。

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

- 八种订阅路由，浏览器 OAuth/设备流登录，无需 API key
- 多账号池与按提供方自动故障转移（quota_aware/priority 等策略）
- 用量仪表盘：26 周 UTC 热力图、token 趋势、配额周期图表
- 内置 Codex web_search、Grok x_search、GPT/Grok 图像生成与 Grok 视频生成工具

## 适用场景

- 用已有的 ChatGPT/Claude/Grok 订阅驱动 DSH 会话，而非申请 API key
- 在多个订阅账号间自动切换以规避配额限制
- 按提供方、账号与时间范围统计 token 用量与配额周期
- 在 DSH 对话中生成与编辑图像、生成短视频、执行网页/X 搜索

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Use your **ChatGPT (Codex)**, **Claude**, **Grok (X Premium)**, **GitHub Copilot**, **Google AI Ultra**, **Kimi Code
> L100: ## Install
> L107: dsh plugin --profile web add dsh-plugin-subscriptions

## 星数曲线

```mermaid
xychart-beta
    title "V1ki/dsh-plugin-subscriptions 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 628 --> 691
    line [633, 640, 642, 644, 646, 656, 658, 659, 661, 665, 669, 672, 673, 676, 678, 681, 682, 683, 684, 685, 686]
```

2026-11-25 633 → 2026-12-24 686（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5f0293c84c16` · [字段定义](../../DATASET.md)*
