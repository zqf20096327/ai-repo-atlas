# Mars-Sea/dsh-commandcode-provider

⭐ 499 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Mars-Sea/dsh-commandcode-provider) · [官网](https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider) · 个人维护 · 中文 README

**为 dsh 提供 Command Code 模型接入的插件**

非官方的 DeepSeek Harness（dsh）LLM provider 插件，从 pi-commandcode-provider 移植。通过一条 `dsh plugin add` 命令注册 `commandcode` provider 路由并接入实时模型目录；功能包括多账户轮换与额度交接、浏览器授权登录、计划层级与免费模型标注、峰值/谷时定价倒计时、会话成本估算、ZDR 路由开关、图片输入与推理强度选择。同时支持 Web 与 dsh-TUI 两种 profile 安装，社区维护，需自备 Command Code 账户与 API key。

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

- 一条 dsh plugin 命令注册 commandcode provider 与实时模型目录
- 多账户自动轮换：额度用尽切换到下一账户，可固定偏好账户
- 带计划层级、FREE 徽章、峰值定价与上下文窗口标注的模型选择器
- 支持浏览器授权登录、ZDR 路由与图片输入

## 适用场景

- 在 dsh 的 Web 界面或终端 UI 中接入 Command Code 模型
- 多个 Command Code 订阅间自动轮换使用额度
- 按计划层级与免费模型筛选可选模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Unofficial DeepSeek Harness LLM provider plugin for **Command Code**, ported from pi-commandcode-provider (MIT).
> L31: - **Plugin bundle** — one `dsh plugin add` installs a `commandcode` provider route with the live model catalog.

## 星数曲线

```mermaid
xychart-beta
    title "Mars-Sea/dsh-commandcode-provider 星数(近 19 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 427 --> 505
    line [447, 433, 465, 473, 474, 477, 482, 483, 486, 487, 488, 489, 490, 491, 494, 495, 497, 496, 499]
```

2026-11-02 447 → 2026-12-05 499（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `5e1e31c221ad` · [字段定义](../../DATASET.md)*
