# V1ki/dsh-plugin-subscriptions

⭐ 672 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/V1ki/dsh-plugin-subscriptions) · 个人维护 · 中文 README

**将 ChatGPT/Claude/Grok 等订阅账号接入 DeepSeek Harness 的 LLM 提供商插件**

DeepSeek Harness 的插件，把 8 种订阅账号（ChatGPT Codex、Claude、Grok、GitHub Copilot、Google AI Ultra、Kimi Code、GLM Coding Plan、Qwen）转换为 DSH 会话可用的 LLM 提供商。认证方式包括浏览器 OAuth、OAuth device flow、凭据导入与平台 API key，凭据本地存储（0600 权限）并自动刷新。功能覆盖实时模型目录、多账号池与按提供商故障转移、配额显示与用量仪表盘（26 周热力图）、内置 web_search/x_search/image_generate/video_generate 工具。要求 DSH >=0.2.0-rc.2。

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

- 8 条订阅路由，浏览器 OAuth/设备流/API key 多种登录方式
- 多账号池与按提供商自动故障转移（quota_aware/priority 等策略）
- 用量仪表盘：26 周热力图、令牌趋势、配额周期图表
- 内置订阅工具：Codex web_search、Grok x_search/视频生成、GPT/Grok 图像生成与编辑

## 适用场景

- 用已有的 ChatGPT/Claude 订阅在 DSH 中调用模型，无需另购 API key
- 在 Web UI 中管理多个订阅账号的登录与配额
- 在会话中直接使用 Grok 的 X 搜索与图像/视频生成工具

## 场景标签

 · 领域:LLM 基础设施/接入管理

## 证据(README 行号)

> L5: Use your **ChatGPT (Codex)**, **Claude**, **Grok (X Premium)**, **GitHub Copilot**, **Google AI Ultra**, **Kimi Code
> L68: ## Providers
> L98: > **DSH compatibility:** Requires DSH `>=0.2.0-rc.2` (DSH `0.1.x` is no longer supported). See Development & DSH co

## 星数曲线

```mermaid
xychart-beta
    title "V1ki/dsh-plugin-subscriptions 星数(近 21 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13"]
    y-axis "stars" 599 --> 678
    line [605, 608, 618, 620, 622, 628, 629, 630, 632, 633, 640, 642, 644, 646, 656, 658, 659, 661, 665, 669, 672]
```

2026-11-14 605 → 2026-12-13 672（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `611d528cdd02` · [字段定义](../../DATASET.md)*
