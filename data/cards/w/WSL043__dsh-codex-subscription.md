# WSL043/dsh-codex-subscription

⭐ 622 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/WSL043/dsh-codex-subscription) · [官网](https://www.npmjs.com/package/dsh-codex-subscription) · 个人维护 · 中文 README

**DSH 插件：用 ChatGPT Plus/Pro 订阅登录使用 Codex 模型与额度**

面向 DeepSeek Harness（DSH）的社区插件，通过 ChatGPT 浏览器登录把 Codex 订阅接入 DSH，无需 OpenAI API Key，也不依赖 Codex CLI。提供模型目录同步与推理档位选择、订阅额度查看与提醒、联网搜索、图片生成与草图画板、ChatGPT 连接器，以及通过 ChatGPT 手机 App 远程控制电脑上的 DSH（Beta，默认关闭）。安装走 DSH 插件页或 dsh 命令；模型与额度以账号实际返回为准，请求失败明确报错，不静默切换付费路由。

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

- ChatGPT 订阅登录使用 Codex 模型，无需 API Key
- 多账号额度查看、去向拆分、续航预测与提醒
- 订阅生图、区域标注编辑与 SVG 笔画草图画板
- ChatGPT 手机 App 配对远程控制 DSH（Beta）

## 适用场景

- 已有 ChatGPT Plus/Pro 订阅，想在 DSH 里直接用 Codex 模型
- 需要监控和管理多个 ChatGPT 账号的订阅额度
- 在手机上远程查看和操作电脑上运行中的 DSH 会话

## 场景标签

`图像生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **把 ChatGPT / Codex 订阅直接接入 DeepSeek Harness**
> L9: 用 ChatGPT Plus / Pro 订阅登录，即可在 DSH 中使用 GPT-6 等 Codex 模型、查额度、联网搜索和生图。无需 OpenAI API Key，也不依赖 Codex CLI。
> L38: 请使用官方 DSH 的兼容版本。插件发布前会验证 DSH 在 npm 上的 `latest` 和 `next` 渠道。可安装的 DSH 版本范围见插件清单中的 `engines.dsh`。

## 星数曲线

```mermaid
xychart-beta
    title "WSL043/dsh-codex-subscription 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 500 --> 624
    line [510, 516, 522, 523, 526, 529, 539, 544, 549, 553, 555, 556, 561, 569, 574, 577, 580, 581, 586, 587, 589, 591, 595, 605, 606, 614]
```

2026-11-19 510 → 2026-12-18 614（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `52f9e2fe60fc` · [字段定义](../../DATASET.md)*
