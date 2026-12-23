# Prism-Shadow/penguin-harness

⭐ 4,142 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Prism-Shadow/penguin-harness) · [官网](https://penguin.ooo/) · 组织维护 · 中文 README

**面向 agent 应用的自进化 Harness OS：调度模型与记忆并自我改进**

以桌面应用、Web App、CLI 和 SDK 形式提供的 Harness OS：多个 agent 应用共享同一基座，由基座统一调度模型 token 与 Agent Memory。内置 20+ 种 RSI 自进化算法（OPRO、APE、ACE 等），通过 Optimizer 与并行 Evaluators 在 Benchmark 上改进 agent 的提示词、Skills、工具与 hooks，仅保留得分更高的版本；模型本身保持固定。还提供浏览器自动化、Computer Use、插件市场、远程机器接入、沙箱与成本统计。桌面版从官网下载，CLI 经 npm 或安装脚本分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20+ RSI 自进化算法，一句话生成 agent 应用并热重载
- 多 agent 应用共享基座，统一调度模型 token 与 Agent Memory
- 浏览器自动化、Computer Use、插件市场与 Agent Sandbox
- 桌面应用、Web App、CLI、SDK 四种形态，1000+ 模型目录

## 适用场景

- 用一句话描述并生成 agent 应用，随后迭代改进
- 在 Benchmark 上自动优化 agent 的提示词与 Skills
- 让 agent 长时间按目标或公司模式持续运行任务
- 通过 Feishu/Telegram/QQ/WeChat 机器人远程控制对话

## 场景标签

`Agent 记忆` `多智能体` `提示工程` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L37: PenguinHarness is a Harness OS: your agent apps run on one base that shares model tokens and Agent Memory, and they
> L39: - 🧩 **Harness OS**: Manage **many agent apps** on one base that schedules model tokens and Agent Memory for all of 
> L55: |RSI algorithms|20+ self-evolution algorithms, such as OPRO, APE and ACE, improve an agent's prompts, Skills, tools

## 星数曲线

```mermaid
xychart-beta
    title "Prism-Shadow/penguin-harness 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3217 --> 4226
    line [3301, 3310, 3326, 3337, 3345, 3350, 3354, 3362, 3373, 3390, 3396, 3399, 3405, 3418, 3426, 3494, 3799, 3830, 3881, 3904, 3914, 3949, 3983, 4008, 4031, 4094, 4142]
```

2026-11-24 3,301 → 2026-12-23 4,142（+841）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `6f2af009e04d` · [字段定义](../../DATASET.md)*
