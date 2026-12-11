# V1ki/dsh-plugin-subscriptions

⭐ 669 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/V1ki/dsh-plugin-subscriptions) · 个人维护

**把 ChatGPT/Claude/Grok 等订阅转为 DeepSeek Harness 的 LLM 供应商插件**

DeepSeek Harness 的插件，将 ChatGPT (Codex)、Claude、Grok (X Premium)、GitHub Copilot 与 Google AI Ultra 五种订阅账号接入为 LLM 供应商，无需 API key：浏览器 OAuth 或设备码登录，Claude 可从 Claude Code 会话导入凭据。提供多账号池与按供应商故障切换（quota_aware/priority）、订阅内置工具（Codex web_search、Grok X 搜索、GPT/Grok 图像生成与 Grok 视频生成）、实时配额状态栏与 26 周用量仪表盘。凭据以 0600 权限存于本地并自动刷新；需 DSH >=0.2.0-rc.2。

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

- 五种订阅账号 OAuth 登录即可作为 LLM 供应商，无需 API key
- 多账号池与按供应商自动故障切换、429 限流等待
- 订阅内置工具：web_search、x_search、image_generate、video_generate
- 实时配额显示与用量仪表盘（26 周热力图、配额周期图表）

## 适用场景

- 已有 ChatGPT/Claude/Grok 订阅，想在 DeepSeek Harness 会话中直接调用
- 为多个订阅账号配置配额感知的自动切换
- 查看各订阅账号的 token 用量与配额周期

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Use your **ChatGPT (Codex)**, **Claude**, **Grok (X Premium)**, **GitHub Copilot**, and **Google AI Ultra** subscrip
> L10: - **Multi-account pools & rate-limit resilience** — automatic per-provider failover (`quota_aware`, `quota_normaliz

## 星数曲线

```mermaid
xychart-beta
    title "V1ki/dsh-plugin-subscriptions 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 592 --> 676
    line [599, 603, 605, 608, 618, 620, 622, 628, 629, 630, 632, 633, 640, 642, 644, 646, 656, 658, 659, 661, 665, 669, 669]
```

2026-11-12 599 → 2026-12-11 669（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `377ff0f03538` · [字段定义](../../DATASET.md)*
