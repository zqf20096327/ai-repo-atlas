# WSL043/dsh-codex-subscription

⭐ 605 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/WSL043/dsh-codex-subscription) · [官网](https://www.npmjs.com/package/dsh-codex-subscription) · 个人维护 · 中文 README

**让 DSH 用户用 ChatGPT 订阅登录调用 Codex 模型的插件**

DeepSeek Harness（DSH）的社区插件：通过 ChatGPT Plus / Pro 订阅浏览器登录，在 DSH 中使用账号目录开放的 Codex 模型、联网搜索、图片生成与编辑，无需 OpenAI API Key，也不依赖 Codex CLI（仅独立子任务需 CLI）。提供额度查看与提醒、多账号管理、草图画板与 Agent 绘图、ChatGPT 手机 App 远程控制（Beta）等功能。安装方式为 DSH 插件页面粘贴包名或 dsh 终端命令，需拥有 Codex 访问权限的 ChatGPT 账户。作者声明近期降低维护频率。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 订阅登录使用 Codex 模型、联网搜索与生图，无需 OpenAI API Key
- 额度详情、去向、提醒与续航预测，支持多账号管理
- 草图画板与 @sketch Agent 绘图，导出 PNG 或可编辑草稿
- ChatGPT 手机 App 配对远程控制 DSH（Beta，默认关闭）

## 适用场景

- 已有 ChatGPT Plus/Pro 订阅，想在 DSH 中调用 Codex 模型
- 在会话中查看订阅额度与用量，超额自动提醒
- 用订阅生成和编辑图片，或让 Agent 在画板上作画
- 通过手机 App 远程操作电脑上正在运行的 DSH

## 场景标签

`图像生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: 用 ChatGPT Plus / Pro 订阅登录，即可在 DSH 中使用 GPT-6 等 Codex 模型、查额度、联网搜索和生图。无需 OpenAI API Key，也不依赖 Codex CLI。
> L38: 请使用官方 DSH 的兼容版本。插件发布前会验证 DSH 在 npm 上的 `latest` 和 `next` 渠道。可安装的 DSH 版本范围见插件清单中的 `engines.dsh`。
> L44: - **推荐：官方桌面端**。DeepSeek 已发布 DeepSeek Harness 桌面版（macOS Apple Silicon、Windows 64 位，预览版、开源），无需配置 Node.js，安装后按下文在插件页面添

## 星数曲线

```mermaid
xychart-beta
    title "WSL043/dsh-codex-subscription 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 486 --> 615
    line [496, 501, 510, 516, 522, 523, 526, 529, 539, 544, 549, 553, 555, 556, 561, 569, 574, 577, 580, 581, 586, 587, 589, 591, 595, 605]
```

2026-11-17 496 → 2026-12-16 605（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `83269a62efbb` · [字段定义](../../DATASET.md)*
