# Mars-Sea/dsh-commandcode-provider

⭐ 520 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Mars-Sea/dsh-commandcode-provider) · [官网](https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider) · 个人维护 · 中文 README

**为 dsh 接入 Command Code 模型的非官方插件**

面向 DeepSeek Harness（dsh）的 LLM provider 插件，移植自 pi-commandcode-provider（MIT），需自备 Command Code 账号/API key，非官方关联。一条 dsh plugin add 命令注册 commandcode provider 路由与实时模型目录；设置页支持多账号（额度轮换、浏览器登录、专属模型）、模型显示名覆盖、上下文限制覆盖、推理力度与图片输入，另提供 /commandcode 用量面板、会话成本估算、峰值计价倒计时与可选 ZDR 路由。Web 与 dsh-TUI 两个 profile 需分别安装。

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

- 一条 dsh plugin add 安装 commandcode provider 与实时模型目录
- 多账号轮换：额度耗尽自动切换，可固定偏好账号
- 模型目录标注套餐档位、FREE/优惠、峰谷计价、图片支持与上下文窗口
- /commandcode 用量面板与会话/回合成本估算

## 适用场景

- 在 dsh 中使用 Command Code 订阅的模型目录
- 多个 Command Code 账号间自动轮换以规避额度上限
- 在终端 TUI 里按套餐/上下文筛选模型并管理 API key

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Unofficial DeepSeek Harness LLM provider plugin for **Command Code**, ported from pi-commandcode-provider (MIT).
> L31: - **Plugin bundle** — one `dsh plugin add` installs a `commandcode` provider route with the live model catalog.
> L21: |Verified engines|dsh `0.2.2-rc.1` through `0.2.2-rc.5`, and `0.3.0-alpha.1`, `0.3.0-rc.1`, `0.3.0-rc.2`, `0.3.0-rc

## 星数曲线

```mermaid
xychart-beta
    title "Mars-Sea/dsh-commandcode-provider 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 488 --> 524
    line [491, 494, 495, 497, 496, 499, 501, 502, 504, 505, 506, 511, 514, 515, 519, 521, 518, 519, 520, 520]
```

2026-11-25 491 → 2026-12-24 520（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `550fc7224938` · [字段定义](../../DATASET.md)*
