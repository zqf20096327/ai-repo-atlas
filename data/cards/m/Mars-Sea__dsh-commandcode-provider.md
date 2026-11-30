# Mars-Sea/dsh-commandcode-provider

⭐ 494 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Mars-Sea/dsh-commandcode-provider) · [官网](https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider) · 个人维护 · 中文 README

**为 dsh 接入 Command Code 模型的 provider 插件**

非官方的 DeepSeek Harness (dsh) LLM provider 插件，从 pi-commandcode-provider 移植，通过 `dsh plugin add` 安装后注册 `commandcode` provider 路由。提供实时模型目录（含套餐档位、FREE 徽章、峰/谷时段、图像支持与上下文窗口标注）、多账户轮换与专用模型路由、浏览器登录与配额面板、会话成本估算、reasoning effort 档位与图像输入、经 Command Code 端点的 web_search、可选 ZDR 路由。需自有 Command Code 账户/密钥，Node.js 24.9+，适配 dsh 0.2.2-rc.1 起的版本线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 带套餐档位与上下文窗口标注的实时模型目录
- 多账户轮换、固定偏好账户与专用模型路由
- /commandcode 用量仪表盘与会话成本估算
- reasoning effort 选择与 Vision 模型图像输入

## 适用场景

- 在 dsh 中使用 Command Code 订阅的 DeepSeek 模型
- 多个 Command Code 账户间自动切换以应对用量上限
- 在终端 UI 中按套餐档位挑选并管理可见模型
- 跟踪各会话/日期范围的 token 与成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Unofficial DeepSeek Harness LLM provider plugin for **Command Code**, ported from pi-commandcode-provider (MIT).
> L31: - **Plugin bundle** — one `dsh plugin add` installs a `commandcode` provider route with the live model catalog.

## 星数曲线

```mermaid
xychart-beta
    title "Mars-Sea/dsh-commandcode-provider 星数(近 19 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30"]
    y-axis "stars" 427 --> 500
    line [441, 443, 445, 447, 433, 465, 473, 474, 477, 482, 483, 486, 487, 488, 489, 490, 491, 494, 494]
```

2026-10-28 441 → 2026-11-30 494（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `6b03d7002644` · [字段定义](../../DATASET.md)*
