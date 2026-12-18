# Mars-Sea/dsh-commandcode-provider

⭐ 515 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Mars-Sea/dsh-commandcode-provider) · [官网](https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider) · 个人维护 · 中文 README

**为 dsh 接入 Command Code 模型的 provider 插件**

非官方的 DeepSeek Harness（dsh）LLM provider 插件，从 pi-commandcode-provider 移植（MIT）。通过一条 `dsh plugin add` 命令注册 commandcode 供应商路由与实时模型目录，提供套餐/免费标识/峰谷/图像支持等标注的模型选择器、多账号轮换、用量仪表盘 /commandcode、会话成本估算、推理力度与图像输入、经 Command Code 的 web search、可选 ZDR 路由。要求 dsh 特定版本与 Node.js >=24.9，需用户自备 Command Code 账号与 API key。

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

- 一条 `dsh plugin add` 安装 provider 路由与实时模型目录
- 多账号轮换：账号用量耗尽自动切换到下一个
- 模型选择器标注套餐层级、FREE 徽章、峰谷时段、图像支持与上下文窗口
- /commandcode 用量仪表盘与按会话/日期的成本分析

## 适用场景

- 在 dsh 的 web 或终端 UI 中接入 Command Code 模型
- 持有多个 Command Code 订阅时自动轮换账号
- 跟踪各账号配额与单次请求成本估算

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: Unofficial DeepSeek Harness LLM provider plugin for **Command Code**, ported from pi-commandcode-provider (MIT).
> L23: |Install — web|`dsh plugin --profile web add @mars-sea/dsh-commandcode-provider@latest`|
> L31: - **Plugin bundle** — one `dsh plugin add` installs a `commandcode` provider route with the live model catalog.

## 星数曲线

```mermaid
xychart-beta
    title "Mars-Sea/dsh-commandcode-provider 星数(近 18 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 485 --> 517
    line [487, 488, 489, 490, 491, 494, 495, 497, 496, 499, 501, 502, 504, 505, 506, 511, 514, 515]
```

2026-11-19 487 → 2026-12-18 515（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `33013048da4b` · [字段定义](../../DATASET.md)*
