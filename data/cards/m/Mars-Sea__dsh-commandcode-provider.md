# Mars-Sea/dsh-commandcode-provider

⭐ 511 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Mars-Sea/dsh-commandcode-provider) · [官网](https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider) · 个人维护 · 中文 README

**给 DeepSeek Harness 接入 Command Code 模型的插件**

非官方的 DeepSeek Harness（dsh）LLM provider 插件，从 pi-commandcode-provider 移植，通过一条 dsh plugin 命令安装 commandcode 模型路由与实时模型目录。提供多账户轮换与专属模型路由、浏览器授权登录、按套餐层级标注的模型选择器（FREE/高峰/图像/上下文窗口）、用量仪表盘 /commandcode、会话成本估算、推理强度与图像输入、web_search 工具接转，以及可选 ZDR 路由。要求 dsh 特定版本范围与 Node.js 24.9+；需用户自备 Command Code 账户与 API key。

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

- 一条 dsh plugin 命令安装 commandcode 路由与实时模型目录
- 多账户自动轮换、账户固定与专属模型路由
- 浏览器授权登录，key 写入本地凭据存储
- /commandcode 用量仪表盘与会话/回合成本估算

## 适用场景

- 在 dsh Web 与终端 UI 中使用 Command Code 账户的模型目录
- 多个 Command Code 订阅账户间自动切换以应对用量上限
- 在模型选择器中按套餐、价格时段、图像支持挑选模型

## 场景标签

 · 领域:LLM 基础设施/插件

## 证据(README 行号)

> L13: Unofficial DeepSeek Harness LLM provider plugin for **Command Code**, ported from pi-commandcode-provider (MIT).
> L31: - **Plugin bundle** — one `dsh plugin add` installs a `commandcode` provider route with the live model catalog.

## 星数曲线

```mermaid
xychart-beta
    title "Mars-Sea/dsh-commandcode-provider 星数(近 16 点)"
    x-axis ["2026-11-17", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 485 --> 513
    line [487, 488, 489, 490, 491, 494, 495, 497, 496, 499, 501, 502, 504, 505, 506, 511]
```

2026-11-17 487 → 2026-12-16 511（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `82259edec656` · [字段定义](../../DATASET.md)*
