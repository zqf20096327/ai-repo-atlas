# V1ki/dsh-plugin-subscriptions

⭐ 672 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/V1ki/dsh-plugin-subscriptions) · 个人维护 · 中文 README

**把 ChatGPT/Claude/Grok 等订阅接入 DSH 的 OAuth 登录插件**

DeepSeek Harness（DSH）的订阅接入插件：将 8 类订阅账号（ChatGPT Codex、Claude、Grok/X Premium、GitHub Copilot、Google AI Ultra、Kimi Code、GLM Coding Plan、Qwen 千问）转换为 DSH 的 LLM 供给通道，支持浏览器 OAuth、设备流或凭据导入登录，凭据以 0600 权限存于本地。提供多账号池与配额感知的自动故障切换、实时模型目录、推理力度选择器，以及 web/x 搜索与图像/视频生成工具，并内置带 26 周热力图的用量仪表盘。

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

- 8 类订阅通道，浏览器 OAuth/设备流/凭据导入登录，无需 API key
- 多账号池与按 provider 的配额感知自动故障切换
- 内置 web_search、x_search、image_generate、video_generate 工具
- 用量仪表盘：26 周热力图、token 趋势与配额周期图表

## 适用场景

- 已有 ChatGPT/Claude 等订阅，想在 DSH 会话中直接调用
- 多账号轮换使用并自动绕开限流窗口
- 统计各订阅账号的 token 消耗与配额周期

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Use your **ChatGPT (Codex)**, **Claude**, **Grok (X Premium)**, **GitHub Copilot**, **Google AI Ultra**, **Kimi Code
> L68: ## Providers

## 星数曲线

```mermaid
xychart-beta
    title "V1ki/dsh-plugin-subscriptions 星数(近 21 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 602 --> 678
    line [608, 618, 620, 622, 628, 629, 630, 632, 633, 640, 642, 644, 646, 656, 658, 659, 661, 665, 669, 672, 672]
```

2026-11-15 608 → 2026-12-14 672（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `73c2797aa5bf` · [字段定义](../../DATASET.md)*
