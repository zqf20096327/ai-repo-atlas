# Mars-Sea/dsh-commandcode-provider

⭐ 530 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Mars-Sea/dsh-commandcode-provider) · [官网](https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider) · 个人维护 · 中文 README

**为 DeepSeek Harness 接入 Command Code 模型的 LLM provider 插件**

非官方的 DeepSeek Harness（dsh）LLM provider 插件，从 pi-commandcode-provider 移植（MIT），需自备 Command Code 账号、API key 或订阅。一条 `dsh plugin add` 命令安装后提供 `commandcode` provider 路由与实时模型目录；功能包括多账号轮换（额度用尽自动切换）、浏览器登录、配额面板、会话/回合成本估算、web search 工具转发、可选 ZDR 路由、推理力度与图像输入。要求 Node.js ≥24.9 与 dsh 0.3.0/0.4.0 系列，Web 与 TUI 两个 profile 需分别安装。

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

- 一条 dsh plugin 命令安装 commandcode provider 路由与实时模型目录
- 多账号轮换：额度用尽自动切换到下一账号，可固定首选账号
- 带套餐层级、FREE 标记、峰谷时段、图像支持与上下文窗口标注的模型选择器
- /commandcode 用量面板：按账号展示 5 小时/周/月配额与成本估算

## 适用场景

- 在 dsh Web 或终端 UI 中使用 Command Code 订阅调用 DeepSeek 模型
- 多个订阅账号间自动轮换以避开用量限制
- 在模型选择器中按套餐与费用标注挑选免费或低价模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Unofficial DeepSeek Harness LLM provider plugin for **Command Code**, ported from pi-commandcode-provider (MIT).
> L31: - **Plugin bundle** — one `dsh plugin add` installs a `commandcode` provider route with the live model catalog.

## 星数曲线

```mermaid
xychart-beta
    title "Mars-Sea/dsh-commandcode-provider 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 492 --> 533
    line [495, 497, 496, 499, 501, 502, 504, 505, 506, 511, 514, 515, 519, 521, 518, 519, 520, 522, 525, 527, 529, 530]
```

2026-12-02 495 → 2026-12-31 530（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `204c441cda76` · [字段定义](../../DATASET.md)*
