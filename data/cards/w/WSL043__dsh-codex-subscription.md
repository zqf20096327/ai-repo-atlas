# WSL043/dsh-codex-subscription

⭐ 680 · JavaScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/WSL043/dsh-codex-subscription) · [官网](https://www.npmjs.com/package/dsh-codex-subscription) · 个人维护 · 中文 README

**把 ChatGPT Plus/Pro 订阅接入 DSH 使用 Codex 模型的插件**

DeepSeek Harness（DSH）的插件，通过 ChatGPT 浏览器登录复用 ChatGPT Plus/Pro 订阅的 Codex 模型额度，无需 OpenAI API Key。功能包括账号与额度管理（多账号切换、阈值提醒、失败自动切号）、订阅联网搜索、图片生成与编辑、草图画板（Beta）、ChatGPT 手机 App 远程控制（Beta）、语音对话与模型目录同步。需先安装 DSH 宿主并通过插件页面或 dsh 命令安装。作者声明已降低维护频率。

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

- 用 ChatGPT 订阅登录调用 Codex 模型，无需 OpenAI API Key
- 多账号额度管理：额度显示、提醒、失败自动切换账号
- 订阅出图与草图画板，支持 Agent 以 SVG 笔画绘图
- ChatGPT 手机 App 配对远控电脑上的 DSH（Beta，默认关闭）

## 适用场景

- 已有 ChatGPT Plus/Pro 订阅，想在 DSH 里用 Codex 模型
- 在输入框实时查看订阅额度并按阈值自动切换账号
- 用订阅能力生成和编辑图片、在画板上让 Agent 作画
- 通过手机 App 远程查看和推进电脑上运行的对话

## 场景标签

`图像生成` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: 用 ChatGPT Plus / Pro 订阅登录，即可在 DSH 中使用 GPT-6 等 Codex 模型、查额度、联网搜索和生图。无需 OpenAI API Key，也不依赖 Codex CLI。
> L51: 请使用官方 DSH 的兼容版本。插件发布前会验证 DSH 在 npm 上的 `latest` 和 `next` 渠道。可安装的 DSH 版本范围见插件清单中的 `engines.dsh`。
> L61: ## 安装

## 星数曲线

```mermaid
xychart-beta
    title "WSL043/dsh-codex-subscription 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 550 --> 685
    line [561, 569, 574, 577, 580, 581, 586, 587, 589, 591, 595, 605, 606, 614, 622, 627, 630, 635, 641, 650, 654, 658, 661, 663, 672, 674, 674]
```

2026-12-03 561 → 2027-01-02 674（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2293dba1bcd6` · [字段定义](../../DATASET.md)*
