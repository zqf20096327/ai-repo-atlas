# WSL043/dsh-codex-subscription

⭐ 635 · JavaScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/WSL043/dsh-codex-subscription) · [官网](https://www.npmjs.com/package/dsh-codex-subscription) · 个人维护 · 中文 README

**在 DeepSeek Harness 中使用 ChatGPT 订阅的额度、模型与远程控制插件**

DSH 插件，通过 ChatGPT Plus/Pro 订阅浏览器登录接入 Codex 模型通道，无需 OpenAI API Key。提供账号与额度管理（多账号、窗口额度、用量统计、重置后重试）、订阅联网搜索、图片生成与草图画板、ChatGPT 连接器、语音对话，以及经 ChatGPT 手机 App 配对的远程控制（Beta，默认关闭）。以 npm 包分发，经 DSH 插件页或 dsh 命令安装，会话与权限由宿主 DSH 管理。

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

- 用 ChatGPT 订阅登录在 DSH 中调用 Codex 模型，无需 API Key
- 多账号额度管理：窗口额度、用量去向、续航预测与重置后重试
- 订阅图片生成与可编辑草图画板，支持 @sketch 让 Agent 绘图
- 经 ChatGPT 手机 App 配对远程控制电脑上的 DSH（Beta，默认关闭）

## 适用场景

- 已有 ChatGPT Plus/Pro 订阅，想在 DSH 里直接调用 Codex 模型
- 同时管理多个 ChatGPT 账号的订阅额度与用量
- 从手机上远程查看和操作电脑上正在运行的 DSH 会话

## 场景标签

`图像生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **把 ChatGPT / Codex 订阅直接接入 DeepSeek Harness**
> L9: 用 ChatGPT Plus / Pro 订阅登录，即可在 DSH 中使用 GPT-6 等 Codex 模型、查额度、联网搜索和生图。无需 OpenAI API Key，也不依赖 Codex CLI。
> L269: 会话、工具审批和工作区权限由 DSH 管理。订阅插件提供 Codex 请求路径，以及上面介绍的设置和工具。排查功能为什么不可用时，先核对 DSH 版本、账号能力、当前模型和设置，再追踪相关工具或请求。

## 星数曲线

```mermaid
xychart-beta
    title "WSL043/dsh-codex-subscription 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 516 --> 645
    line [526, 529, 539, 544, 549, 553, 555, 556, 561, 569, 574, 577, 580, 581, 586, 587, 589, 591, 595, 605, 606, 614, 622, 627, 630, 635]
```

2026-11-23 526 → 2026-12-22 635（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2239c7222bb6` · [字段定义](../../DATASET.md)*
