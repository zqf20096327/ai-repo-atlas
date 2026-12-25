# wan-huiyan/agent-review-panel

⭐ 40 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/wan-huiyan/agent-review-panel) · 个人维护

**Claude Code 插件：多智能体对抗式代码/方案评审团**

以 Claude Code 插件形式运行的结构化多视角评审工具：每次运行将同一 Claude 模型拆分为 4–6 个持不同立场的 reviewer（如 Correctness Hawk、Security Auditor），先独立评审再互相辩论，由独立 judge 步骤依据源码证据裁决分歧，输出 markdown 报告、过程日志与交互式 HTML 仪表盘三个文件。仅运行于 Claude Code 表面（CLI/IDE 扩展/Desktop Code 标签）与 Agent SDK，reviewer 模型为 Opus，官方注明单次成本约 $3–$20、耗时 6–15 分钟，且定位为高风险评审而非日常 code review。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 4–6 个多立场 reviewer 独立评审→辩论→judge 裁决的流水线
- 反群体思维机制：盲评终分、谄媚检测、相关偏差警告
- 9 组自动检测信号与内置领域清单；可选 VoltAgent 专家 agent 自动路由
- 输出 markdown 报告、逐字过程日志与交互式 HTML 仪表盘

## 适用场景

- 对安全敏感代码或难回退的架构决策做多方评审
- 对方案/文档做红队式压力测试
- 感觉自己离问题太近时获取独立视角

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: **4–6 AI reviewers independently evaluate your code, plan, or docs, debate each other's findings, then a judge resol
> L15: > Runs only on Claude Code surfaces (CLI, IDE extension, Desktop "Code" tab) and the Claude Agent SDK. Does not wor
> L76: The panel forces the same model to take multiple passes from assigned, divergent stances — Correctness Hawk, Securi

## 星数曲线

```mermaid
xychart-beta
    title "wan-huiyan/agent-review-panel 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-05", "2026-12-24", "2026-12-25"]
    y-axis "stars" 36 --> 41
    line [37, 38, 39, 40, 40]
```

2026-11-26 37 → 2026-12-25 40（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a82642ea26f7` · [字段定义](../../DATASET.md)*
