# WSL043/dsh-codex-subscription

⭐ 658 · JavaScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/WSL043/dsh-codex-subscription) · [官网](https://www.npmjs.com/package/dsh-codex-subscription) · 个人维护 · 中文 README

**让 DSH 通过 ChatGPT 订阅使用 Codex 模型的插件**

DeepSeek Harness（DSH）的插件：用户用 ChatGPT Plus / Pro 订阅浏览器登录后，可在 DSH 会话中选择账号目录开放的 Codex 模型与推理档位，无需 OpenAI API Key。提供订阅联网搜索、图片生成与草图画板、额度查看与提醒、多账号切换、ChatGPT 连接器、ChatGPT 手机 App 远程控制（Beta）等功能。以 npm 包形式通过 DSH 插件页或 dsh CLI 安装，要求拥有 Codex 访问权限的 ChatGPT 账户；作者声明近期降低维护频率。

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

- 订阅登录即可在 DSH 中使用 Codex 模型，无需 API Key
- 模型目录随账号同步，支持推理档位、速度档位与多账号管理
- 订阅出图、区域编辑与 Agent 绘图草图画板（Beta）
- ChatGPT 手机 App 配对远程控制电脑上的 DSH（Beta）

## 适用场景

- 在 DSH 中直接使用 ChatGPT 订阅额度跑 Codex 模型
- 查看和管理多个 ChatGPT 账号的订阅额度与用量
- 在手机上通过 ChatGPT App 继续操作电脑上的 DSH 会话

## 场景标签

`图像生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: 用 ChatGPT Plus / Pro 订阅登录，即可在 DSH 中使用 GPT-6 等 Codex 模型、查额度、联网搜索和生图。无需 OpenAI API Key，也不依赖 Codex CLI。
> L45: 请使用官方 DSH 的兼容版本。插件发布前会验证 DSH 在 npm 上的 `latest` 和 `next` 渠道。可安装的 DSH 版本范围见插件清单中的 `engines.dsh`。
> L267: 会话、工具审批和工作区权限由 DSH 管理。订阅插件提供 Codex 请求路径，以及上面介绍的设置和工具。排查功能为什么不可用时，先核对 DSH 版本、账号能力、当前模型和设置，再追踪相关工具或请求。

## 星数曲线

```mermaid
xychart-beta
    title "WSL043/dsh-codex-subscription 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 533 --> 669
    line [544, 549, 553, 555, 556, 561, 569, 574, 577, 580, 581, 586, 587, 589, 591, 595, 605, 606, 614, 622, 627, 630, 635, 641, 650, 654, 658]
```

2026-11-27 544 → 2026-12-26 658（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ccefe44e62cb` · [字段定义](../../DATASET.md)*
