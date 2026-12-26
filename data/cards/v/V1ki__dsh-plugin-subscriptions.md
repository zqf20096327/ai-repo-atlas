# V1ki/dsh-plugin-subscriptions

⭐ 686 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/V1ki/dsh-plugin-subscriptions) · 个人维护 · 中文 README

**把多种订阅账号转成 DSH LLM 提供方的插件**

DeepSeek Harness（DSH）的插件：将 ChatGPT (Codex)、Claude、Grok (X Premium)、GitHub Copilot、Google AI Ultra、Kimi Code、GLM Coding Plan、Qwen 八类订阅账号接入为 LLM 提供方，支持浏览器 OAuth / 设备流 / 凭据导入登录，无需 API key。提供每提供方与每模型的自定义配置、多账号池与 429 限流退避、内置 web/x 搜索与图像视频生成工具，以及配额状态条与 26 周用量看板。凭据以 0600 权限存于本地文件。要求 DSH >=0.2.0-rc.2。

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

- 八类订阅路由，浏览器 OAuth/设备流登录，无需 API key
- 多账号池与按提供方自动故障转移（quota_aware/quota_normalized/priority）
- 内置 Codex web_search、Grok x_search、image_generate、video_generate 工具
- 配额状态条与用量看板（26 周热力图、token 趋势、配额周期图）

## 适用场景

- 在 DSH 会话中直接使用已有的 ChatGPT/Claude/Grok 订阅额度
- 为多个订阅账号统一查看配额与用量统计
- 在对话中调用各家托管的搜索与图像/视频生成工具

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Use your **ChatGPT (Codex)**, **Claude**, **Grok (X Premium)**, **GitHub Copilot**, **Google AI Ultra**, **Kimi Code
> L100: ## Install
> L102: > **DSH compatibility:** Requires DSH `>=0.2.0-rc.2`. Plugin `0.11.0` was tested with DSH `0.3.0-rc.1`. See Develo

## 星数曲线

```mermaid
xychart-beta
    title "V1ki/dsh-plugin-subscriptions 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 638 --> 690
    line [642, 644, 646, 656, 658, 659, 661, 665, 669, 672, 673, 676, 678, 681, 682, 683, 684, 685, 686, 685, 686]
```

2026-11-27 642 → 2026-12-26 686（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1da86b82547f` · [字段定义](../../DATASET.md)*
