# macd2/Crew

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/macd2/Crew) · [官网](https://crew.forgecoreai.com) · 组织维护

**Hermes Agent 插件：一条消息生成带证明验收的看板任务**

Hermes Agent 的插件，将一条 /crew 消息转换为看板上的任务卡片：写卡时生成目标、产物、验收命令与 token 预算的卡片契约，由协调者持有卡片直到证明命令退出码为 0 才算完成；支持最多六张卡并行、卡 stuck 时的治愈/重试/重划、本地仪表盘实时展示运行与工具调用。以 lineups JSON 定义专属团队角色，提供 Desktop 原生 UI 与浏览器仪表盘，自托管无遥测。要求 Hermes Agent 0.21.5+ 与 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 卡片完成由 proof 命令退出码强制验收（tool guard 保证）
- 一条消息扇出最多六张并行卡片，每卡设 token 硬预算
- lineups 机制用一个 JSON 文件定义专用团队角色（内置 security/design/pentest 示例）
- 本地仪表盘实时展示每张卡的运行、会话、工具调用与裁决

## 适用场景

- 用一条对话指令派发并跟踪多步开发任务的完成与验收
- 按安全/设计/渗透测试等预设角色组组建专属 agent 团队
- 自托管环境下的多 agent 任务编排与过程可视化

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L20: **The smart kanban replacement for Hermes Agent.** Hermes
> L28: Crew asks only what it needs to deliver a good result (five questions at most, often none), writes a
> L30: hands the card to a **coordinator** that owns it until the proof command exits 0. You get the verified

## 星数曲线

```mermaid
xychart-beta
    title "macd2/Crew 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-16", "2026-12-19"]
    y-axis "stars" 21 --> 28
    line [22, 23, 24, 25, 27, 27]
```

2026-11-20 22 → 2026-12-19 27（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7cd678f1dc50` · [字段定义](../../DATASET.md)*
