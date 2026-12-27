# WSL043/dsh-codex-subscription

⭐ 661 · JavaScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/WSL043/dsh-codex-subscription) · [官网](https://www.npmjs.com/package/dsh-codex-subscription) · 个人维护 · 中文 README

**DSH 插件：用 ChatGPT 订阅接入 Codex 模型与出图**

DeepSeek Harness（DSH）的插件，通过 ChatGPT Plus/Pro 订阅登录，在 DSH 中使用 Codex 模型聊天、联网搜索、生成与编辑图片、查看订阅额度，无需 OpenAI API Key。核心机制：浏览器登录订阅账号、读取账号模型目录、管理多账号与额度提醒。支持 ChatGPT 手机 App 配对远程控制（Beta，默认关闭）、草图画板、语音对话、Skydive 桌面操作等扩展功能。通过 DSH 插件页面或 dsh 命令安装，需持有 Codex 访问权限的 ChatGPT 账户。作者声明近期降低维护频率。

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

- 订阅登录后在 DSH 中使用 Codex 模型与联网搜索，无需 API Key
- 多账号管理与额度详情、用量统计、续航预测与阈值提醒
- 订阅生图、参考图编辑与草图画板（支持 Agent 绘图）
- ChatGPT 手机 App 配对远程控制 DSH（Beta）

## 适用场景

- 已有 ChatGPT Plus/Pro 订阅，想在 DSH 中使用 GPT-6 等 Codex 模型
- 需要查看和管理多个 ChatGPT 账号的订阅额度与用量
- 通过手机 App 远程操作电脑上运行的 DSH 会话

## 场景标签

`图像生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **把 ChatGPT / Codex 订阅直接接入 DeepSeek Harness**
> L9: 用 ChatGPT Plus / Pro 订阅登录，即可在 DSH 中使用 GPT-6 等 Codex 模型、查额度、联网搜索和生图。无需 OpenAI API Key，也不依赖 Codex CLI。
> L61: 1. 打开 DSH 的 **插件 → 添加插件**。
> L78: dsh plugin --profile web add dsh-codex-subscription@3.6.5

## 星数曲线

```mermaid
xychart-beta
    title "WSL043/dsh-codex-subscription 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 538 --> 672
    line [549, 553, 555, 556, 561, 569, 574, 577, 580, 581, 586, 587, 589, 591, 595, 605, 606, 614, 622, 627, 630, 635, 641, 650, 654, 658, 661]
```

2026-11-28 549 → 2026-12-27 661（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `32e6ad311fbf` · [字段定义](../../DATASET.md)*
