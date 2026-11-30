# WSL043/dsh-codex-subscription

⭐ 555 · JavaScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/WSL043/dsh-codex-subscription) · [官网](https://www.npmjs.com/package/dsh-codex-subscription) · 个人维护 · 中文 README

**让 DSH 插件用户用 ChatGPT 订阅调用 Codex 模型与生图**

DeepSeek Harness（DSH）的订阅接入插件：用 ChatGPT Plus/Pro 账号浏览器登录后，在 DSH 中使用 Codex 订阅模型、订阅联网搜索、图片生成与编辑，无需 OpenAI API Key。提供多账号切换、短周期/每周额度查看与提醒、草图画板与 Agent 绘图、经 OpenAI 远程连接服务用 ChatGPT 手机 App 远程控制电脑上的 DSH（Beta，默认关闭）。以 npm 包形式发布，通过 DSH 插件页面或 `dsh plugin` 命令安装；功能开放以账号实际返回为准。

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

- ChatGPT 订阅登录即可在 DSH 使用 Codex 模型，无需 API Key
- 多账号管理与短周期/每周额度详情、提醒与续航预测
- 订阅生图、区域标注编辑与 Beta 草图画板（含 @sketch Agent 绘图）
- ChatGPT 手机 App 远程控制电脑端 DSH（Beta，默认关闭）

## 适用场景

- 已有 ChatGPT Plus/Pro 订阅，想在 DSH 里直接用 Codex 模型
- 在会话中实时查看订阅额度并接收耗尽提醒
- 用订阅生成和编辑图片、在草图画板上让 Agent 作画
- 外出时用 ChatGPT 手机 App 继续操作电脑上的 DSH

## 场景标签

`图像生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: 用 ChatGPT Plus / Pro 订阅登录，即可在 DSH 中使用 GPT-6 等 Codex 模型、查额度、联网搜索和生图。无需 OpenAI API Key，也不依赖 Codex CLI。
> L41: - **推荐：官方桌面端**。DeepSeek 已发布 DeepSeek Harness 桌面版（macOS Apple Silicon、Windows 64 位，预览版、开源），无需配置 Node.js，安装后按下文在插件页面添
> L246: 会话、工具审批和工作区权限由 DSH 管理。订阅插件提供 Codex 请求路径，以及上面介绍的设置和工具。排查功能为什么不可用时，先核对 DSH 版本、账号能力、当前模型和设置，再追踪相关工具或请求。

## 星数曲线

```mermaid
xychart-beta
    title "WSL043/dsh-codex-subscription 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 225 --> 585
    line [288, 297, 307, 324, 327, 329, 255, 406, 426, 437, 448, 467, 478, 484, 496, 501, 510, 516, 522, 523, 526, 529, 539, 544, 549, 553, 555]
```

2026-10-28 288 → 2026-11-30 555（+267）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `de630f03ae3e` · [字段定义](../../DATASET.md)*
