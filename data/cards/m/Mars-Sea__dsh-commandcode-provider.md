# Mars-Sea/dsh-commandcode-provider

⭐ 515 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Mars-Sea/dsh-commandcode-provider) · [官网](https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider) · 个人维护

**为 DeepSeek Harness 添加 Command Code 模型接入的插件**

非官方的 DeepSeek Harness（dsh）LLM provider 插件，从 pi-commandcode-provider（MIT）移植，为 dsh 增加 commandcode 供应商路由：安装后提供实时模型目录、按套餐层级的模型标注（free/deal、峰谷时段、图像支持、上下文窗口）、多账号轮换与配额面板、会话与回合成本估算、用量仪表盘（/commandcode）、推理力度选择、Vision 模型图像输入、由 Command Code 端点服务的 web_search 工具，以及可选 ZDR 路由。需自备 Command Code 账号与 API key；Web 与 dsh-TUI 两个 profile 需分别安装。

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

- 一条 dsh plugin add 安装 commandcode 供应商路由与实时模型目录
- 多账号轮换：账号耗尽自动切换，可固定偏好账号
- 模型选择器标注套餐层级、峰谷、图像支持与上下文窗口
- /commandcode 用量仪表盘按账号报告使用情况

## 适用场景

- 在 dsh 中通过 Command Code 订阅调用模型
- 管理多个 Command Code 账号并自动轮换配额
- 在终端 TUI 中查看模型目录与费用估算

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Unofficial DeepSeek Harness LLM provider plugin for **Command Code**, ported from pi-commandcode-provider (MIT).
> L31: - **Plugin bundle** — one `dsh plugin add` installs a `commandcode` provider route with the live model catalog.
> L40: - **Web search** — the dsh `web_search` tool is served by Command Code (`/v1/web-search`) with the same key and end

## 星数曲线

```mermaid
xychart-beta
    title "Mars-Sea/dsh-commandcode-provider 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 485 --> 516
    line [487, 488, 489, 490, 491, 494, 495, 497, 496, 499, 501, 502, 504, 505, 506, 511, 514]
```

2026-11-18 487 → 2026-12-17 514（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `94f92da2ca74` · [字段定义](../../DATASET.md)*
