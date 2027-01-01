# Prism-Shadow/penguin-harness

⭐ 4,236 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Prism-Shadow/penguin-harness) · [官网](https://penguin.ooo/) · 组织维护 · 中文 README

**给开发者的多模型自进化 agent 运行底座（Harness OS）**

一个 Harness OS：在统一底座上管理多个 agent 应用，调度模型 token 与共享 Agent Memory；内置 20+ RSI 算法（OPRO/APE/ACE 等）在模型固定的情况下迭代优化 agent 的提示词、Skills、工具与 hooks，Evaluator 按 Benchmark 分数决定是否保留新版本。提供桌面应用、Web App、CLI 和 SDK 四种形态，带 App Center、插件市场、Sandbox、成本中心与远程机器接入。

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

- 20+ RSI 自进化算法优化 agent 提示词/Skills/工具/hooks，模型保持固定
- 统一底座管理多个 agent 应用，共享模型 token 调度与 Agent Memory
- 桌面应用内置浏览器自动化与 Computer Use，agent 可操作桌面程序
- Agent API 通过 HTTP 对话并以 AMSP 流读取运行结果

## 适用场景

- 一句话描述生成一个 agent 应用并热更新迭代
- 在自进化工作台上用 Benchmark 迭代优化 agent 提示词
- 把 Feishu/Telegram/QQ/微信对话接入 agent 机器人
- 集中查看各 agent 的 token 消耗与成本

## 场景标签

`Agent 框架` `Agent 记忆` `提示工程` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L35: PenguinHarness is a Harness OS: your agent apps run on one base that shares model tokens and Agent Memory, and they
> L53: |RSI algorithms|20+ self-evolution algorithms, such as OPRO, APE and ACE, improve an agent's prompts, Skills, tools
> L66: |SDK and CLI|Embed the engine with `@prismshadow/penguin-core`, or run tasks from the `penguin` command.|SDK, CLI|

## 星数曲线

```mermaid
xychart-beta
    title "Prism-Shadow/penguin-harness 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3287 --> 4322
    line [3373, 3390, 3396, 3399, 3405, 3418, 3426, 3494, 3799, 3830, 3881, 3904, 3914, 3949, 3983, 4008, 4031, 4094, 4142, 4149, 4165, 4187, 4199, 4206, 4223, 4231, 4236]
```

2026-12-03 3,373 → 2027-01-01 4,236（+863）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a4562e3f0372` · [字段定义](../../DATASET.md)*
