# Mars-Sea/dsh-commandcode-provider

⭐ 519 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Mars-Sea/dsh-commandcode-provider) · [官网](https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider) · 个人维护

**为 DeepSeek Harness 接入 Command Code 模型的 provider 插件**

非官方的 DeepSeek Harness（dsh）LLM provider 插件，从 pi-commandcode-provider 移植，需自备 Command Code 账号与 API key。一条 dsh plugin add 命令注册 commandcode 路由并拉取实时模型目录；提供多账号轮换、套餐配额面板、会话成本估算、用量仪表盘、浏览器授权登录、ZDR 可选路由、推理力度与图像输入等能力。支持 Web 与终端 UI 两种 profile，各自独立安装插件；要求 dsh 特定版本区间与 Node.js ≥24.9。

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

- 一条 dsh plugin add 安装 commandcode provider 路由与实时模型目录
- 多账号轮换：额度耗尽自动切换下一账号
- /commandcode 用量仪表盘与套餐/配额/成本估算面板
- 浏览器授权登录与 ZDR（零数据保留）可选路由

## 适用场景

- 在 dsh 中通过 Command Code 订阅使用其模型目录
- 多个 Command Code 账号间自动轮换以避免额度中断
- 在终端 UI 中按套餐档位筛选和选择模型
- 跟踪每会话与每轮次的 token 用量与费用估算

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Unofficial DeepSeek Harness LLM provider plugin for **Command Code**, ported from pi-commandcode-provider (MIT).
> L31: - **Plugin bundle** — one `dsh plugin add` installs a `commandcode` provider route with the live model catalog.

## 星数曲线

```mermaid
xychart-beta
    title "Mars-Sea/dsh-commandcode-provider 星数(近 19 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 487 --> 524
    line [490, 491, 494, 495, 497, 496, 499, 501, 502, 504, 505, 506, 511, 514, 515, 519, 521, 518, 519]
```

2026-11-23 490 → 2026-12-22 519（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `359dc5632a03` · [字段定义](../../DATASET.md)*
