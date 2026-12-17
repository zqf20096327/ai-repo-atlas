# V1ki/dsh-plugin-subscriptions

⭐ 678 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/V1ki/dsh-plugin-subscriptions) · 个人维护 · 中文 README

**将订阅账号接入 DeepSeek Harness 的登录型 LLM 插件**

DeepSeek Harness（DSH）的插件，把用户的 ChatGPT (Codex)、Claude、Grok、GitHub Copilot、Google AI Ultra、Kimi Code、GLM Coding Plan、Qwen 八类订阅转成 DSH 可用的 LLM 接入通道：在 Web UI 中完成 OAuth 登录，无需 API key。提供实时模型目录、多账号池与限流自动切换、内置 web_search/x_search/image_generate/video_generate 工具，以及带 26 周热力图的用量面板。凭据以 0600 权限存于本地并自动刷新。需 DSH >=0.2.0-rc.2。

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

- 八类订阅通道，OAuth/设备流登录，无需 API key
- 多账号池、按 provider 自动 failover 与 429 窗口等待
- 内置 web_search、x_search、image_generate、video_generate 工具
- 用量面板：26 周 UTC 热力图、token 趋势与配额周期图表

## 适用场景

- 把已有的 ChatGPT/Claude/Grok 订阅接到 DSH 会话里使用
- 管理多个订阅账号的配额与自动切换
- 在对话中生成并内联查看图片与视频

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Use your **ChatGPT (Codex)**, **Claude**, **Grok (X Premium)**, **GitHub Copilot**, **Google AI Ultra**, **Kimi Code
> L102: > **DSH compatibility:** Requires DSH `>=0.2.0-rc.2`. Plugin `0.11.0` was tested with DSH `0.3.0-rc.1`. See Develo
> L107: dsh plugin --profile web add dsh-plugin-subscriptions

## 星数曲线

```mermaid
xychart-beta
    title "V1ki/dsh-plugin-subscriptions 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 615 --> 683
    line [620, 622, 628, 629, 630, 632, 633, 640, 642, 644, 646, 656, 658, 659, 661, 665, 669, 672, 673, 676, 678]
```

2026-11-18 620 → 2026-12-17 678（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `21f1ba894369` · [字段定义](../../DATASET.md)*
