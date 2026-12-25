# emcie-co/parlant

⭐ 18,423 · Python · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/emcie-co/parlant) · [官网](https://www.parlant.io) · 组织维护 · 中文 README

**面向开发者的客户服务 AI agent 构建与运行平台**

开源平台，用于构建和运营面向客户的对话 agent（客服/销售/获客）。核心机制是策略目录：每次对话回合筛选相关策略、流程、工具与固定话术投入模型，带工具调用与回复前置校验、人工接管、模拟测试会话、对话分析与可观测性。通过用户自己的编码 agent（如 Claude Code）驱动搭建，提供 Dashboard 托管与本地自托管两种运行方式，Python 3.10–3.14 环境，pip 安装后经 SDK 编写 agent 行为。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`maintenance` — 距上次 push 97.5 天,年发版 8,43 位贡献者
- 涨星:近 1 天 **-2**(自 20261016 起算)
- 安装:pypi 包 `parlant` 月下载 5,347

## 能力要点

- 按回合筛选策略/流程/工具/固定话术的编排机制
- 工具与回复的前置校验及人工接管
- 支持 OpenAI、Anthropic、Gemini、LiteLLM 及自定义 provider
- 模拟测试会话、对话分析与回复到策略的链路追踪

## 适用场景

- 为网站或应用搭建自动客服 agent
- 搭建产品问答与线索收集的销售 agent
- 需要 agent 严格遵循企业策略的客户对话场景

## 场景标签

`聊天机器人` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L46: **Parlant** is the open platform for building CX agents with AI. It comes with all the parts every customer-facing 
> L129: Most AI frameworks, and the code a coding agent writes on top of them, are built for that left column: for assista

## 星数曲线

```mermaid
xychart-beta
    title "emcie-co/parlant 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 18339 --> 18432
    line [18346, 18349, 18356, 18358, 18360, 18362, 18366, 18365, 18364, 18370, 18384, 18400, 18405, 18406, 18415, 18416, 18418, 18420, 18421, 18423, 18422, 18425, 18422, 18423, 18423]
```

2026-11-26 18,346 → 2026-12-25 18,423（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-23 · 置信度 high · 依据 README sha `d6d455b9bc3d` · [字段定义](../../DATASET.md)*
