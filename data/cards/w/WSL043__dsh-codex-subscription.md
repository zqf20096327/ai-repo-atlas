# WSL043/dsh-codex-subscription

⭐ 641 · JavaScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/WSL043/dsh-codex-subscription) · [官网](https://www.npmjs.com/package/dsh-codex-subscription) · 个人维护 · 中文 README

**把 ChatGPT/Codex 订阅接入 DSH 的插件：免 API Key 用 Codex 模型**

DeepSeek Harness（DSH）的插件，用 ChatGPT Plus / Pro 订阅 OAuth 登录后在 DSH 会话中使用 Codex 模型，无需 OpenAI API Key，也不依赖 Codex CLI。提供模型目录同步、推理档位与速度档位选择、订阅联网搜索与网页读取、图片生成编辑与草图画板、多账号额度查看与提醒，以及经 ChatGPT 手机 App 远程控制 DSH（Beta）。安装经由 DSH 插件页面或 dsh 命令行；README 声明近期降低维护频率。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OAuth 订阅登录使用 Codex 模型，无需 OpenAI API Key
- 多账号额度查看、额度提醒与故障自动切号
- 订阅出图、区域标注编辑与 SVG 笔画草图画板（Beta）
- ChatGPT 手机 App 配对远程控制 DSH（Beta）

## 适用场景

- 在 DSH 里用已有 ChatGPT 订阅调用 Codex 模型对话
- 查看订阅额度余量、重置时间并接收提醒
- 在手机上继续操作电脑上运行的 DSH 会话

## 场景标签

`图像生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: 用 ChatGPT Plus / Pro 订阅登录，即可在 DSH 中使用 GPT-6 等 Codex 模型、查额度、联网搜索和生图。无需 OpenAI API Key，也不依赖 Codex CLI。
> L69: 4. 打开 **设置 → Codex 订阅**，登录 ChatGPT，然后在会话中选择 Codex 模型。

## 星数曲线

```mermaid
xychart-beta
    title "WSL043/dsh-codex-subscription 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 515 --> 652
    line [526, 529, 539, 544, 549, 553, 555, 556, 561, 569, 574, 577, 580, 581, 586, 587, 589, 591, 595, 605, 606, 614, 622, 627, 630, 635, 641]
```

2026-11-24 526 → 2026-12-23 641（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0c38751e8a7c` · [字段定义](../../DATASET.md)*
