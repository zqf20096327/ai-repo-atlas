# WSL043/dsh-codex-subscription

⭐ 654 · JavaScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/WSL043/dsh-codex-subscription) · [官网](https://www.npmjs.com/package/dsh-codex-subscription) · 个人维护 · 中文 README

**DSH 插件：用 ChatGPT 订阅登录调用 Codex 模型、生图、搜索与额度管理**

DeepSeek Harness（DSH）的插件，把 ChatGPT Plus / Pro 订阅接入 DSH：通过浏览器登录 ChatGPT 账号后，在 DSH 会话中选择 Codex 模型与推理档位，无需 OpenAI API Key，也不依赖 Codex CLI。提供多账号与额度管理、订阅联网搜索与网页读取、图片生成编辑、草图画板、ChatGPT 手机 App 远程控制、语音对话等。安装依赖已运行的 DSH 宿主（桌面版/便携版/命令行），支持 DSH 0.4 的预发布线，部分功能（手机远控、草图画板、语音）为 Beta 且默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 订阅登录使用 Codex 模型，无需 OpenAI API Key 与 Codex CLI
- 多账号管理、额度查看、失败自动切号与额度提醒
- 订阅联网搜索、网页读取来源链与 ChatGPT 连接器（GitHub/Gmail 等）
- 图片生成与可编辑草图画板，支持 @sketch Agent 绘图

## 适用场景

- 已有 ChatGPT 订阅，想在 DSH 中直接使用 Codex 模型
- 管理多个 ChatGPT 账号的额度与切换
- 在 ChatGPT 手机 App 上远程操作电脑上的 DSH 会话
- 用订阅生成和编辑图片、通过画板让 Agent 作画

## 场景标签

`图像生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **把 ChatGPT / Codex 订阅直接接入 DeepSeek Harness**
> L9: 用 ChatGPT Plus / Pro 订阅登录，即可在 DSH 中使用 GPT-6 等 Codex 模型、查额度、联网搜索和生图。无需 OpenAI API Key，也不依赖 Codex CLI。
> L60: 1. 打开 DSH 的 **插件 → 添加插件**。

## 星数曲线

```mermaid
xychart-beta
    title "WSL043/dsh-codex-subscription 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 517 --> 662
    line [529, 539, 544, 549, 553, 555, 556, 561, 569, 574, 577, 580, 581, 586, 587, 589, 591, 595, 605, 606, 614, 622, 627, 630, 635, 641, 650]
```

2026-11-25 529 → 2026-12-24 650（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `299bb11e5d7c` · [字段定义](../../DATASET.md)*
