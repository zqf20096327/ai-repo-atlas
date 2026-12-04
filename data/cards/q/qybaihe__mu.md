# qybaihe/mu

⭐ 627 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/qybaihe/mu) · [官网](https://usemu.dev) · 个人维护

**给编码 agent 的判断内核：小模型处理 41 类是/否决策**

mu 构建在 pi 之上，把编码 agent 循环中的 41 类是/否决策交给一个小的 judge 模型：过滤长输出以省 token、在 Judge 模式下代行命令审批并拦截提示注入、检测中途停止或漂移的运行。判决写入本地 ledger，可 shadow 模式对比 judge。默认 judge 为 TypeSafe 托管的 Jev，可换 mude 本地模型或任意 LLM。提供 npm 命令行工具与 macOS/Windows/Linux 桌面应用，README 报告 Terminal-Bench 2.1 通过率 68.2% 对 pi 的 58.7%。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 41 个决策点，34 个默认直接执行判决，全部记录进本地 ledger
- Judge 模式审批命令，并逐段筛查网页/MCP 输出中的提示注入
- shadow 模式记录判决不执行，便于切换前对比 judge
- judge 可替换：Jev、本地 mude 1.0、Hugging Face 决策模型或任意 LLM

## 适用场景

- 减少编码 agent 会话中的 token 浪费与人工审批点击
- 拦截半途而废或未经验证就宣告完成的 agent 运行
- 为 agent 流程中的提示注入内容做预筛

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: Asking the main model each of these costs tokens and its attention, and fixed rules get them wrong too often. mu as
> L29: mu comes as a command-line tool, `mu`, which does everything pi does and adds the judgment kernel, and as a desktop

## 星数曲线

```mermaid
xychart-beta
    title "qybaihe/mu 星数(近 25 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 536 --> 635
    line [563, 568, 544, 583, 591, 596, 601, 603, 604, 605, 608, 609, 610, 612, 614, 615, 616, 619, 620, 621, 623, 625, 626, 627, 627]
```

2026-11-01 563 → 2026-12-04 627（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b180b9c11219` · [字段定义](../../DATASET.md)*
