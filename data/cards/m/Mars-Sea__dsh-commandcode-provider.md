# Mars-Sea/dsh-commandcode-provider

⭐ 530 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Mars-Sea/dsh-commandcode-provider) · [官网](https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider) · 个人维护

**为 DeepSeek Harness (dsh) 接入 Command Code 模型的插件**

非官方的 DeepSeek Harness LLM provider 插件，从 pi-commandcode-provider 移植（MIT）。通过一条 `dsh plugin add` 安装 commandcode 模型路由与实时模型目录，提供多账号轮换、浏览器授权登录、套餐配额面板、会话/回合成本估算、用量仪表盘（/commandcode）、推理等级与图像输入、web_search 工具转发及可选 ZDR 路由。面向已有 Command Code 账号或 API key 的 dsh 用户；要求 dsh 特定版本线与 Node.js ≥24.9，未与 Command Code, Inc. 关联。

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

- 一条 dsh plugin add 安装 commandcode 模型路由与实时模型目录
- 多账号轮换：配额耗尽自动切换下一账号，可固定或路由专用账号
- 浏览器授权登录、套餐/5 小时/周/月配额面板与成本估算
- dsh web_search 工具经 Command Code 端点（/v1/web-search）转发

## 适用场景

- 在 dsh（Web/TUI）中通过 Command Code 订阅调用模型
- 多订阅账号在用量超限时自动轮换
- 查看按账号/日期的 token、成本与失败统计

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Unofficial DeepSeek Harness LLM provider plugin for **Command Code**, ported from pi-commandcode-provider (MIT).
> L31: - **Plugin bundle** — one `dsh plugin add` installs a `commandcode` provider route with the live model catalog.

## 星数曲线

```mermaid
xychart-beta
    title "Mars-Sea/dsh-commandcode-provider 星数(近 22 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 493 --> 533
    line [497, 496, 499, 501, 502, 504, 505, 506, 511, 514, 515, 519, 521, 518, 519, 520, 522, 525, 527, 529, 530, 530]
```

2026-12-03 497 → 2027-01-01 530（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d8844759a964` · [字段定义](../../DATASET.md)*
