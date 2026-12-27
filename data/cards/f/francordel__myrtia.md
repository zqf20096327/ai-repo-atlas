# francordel/myrtia

⭐ 42 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/francordel/myrtia) · [官网](https://myrtia.ai) · 个人维护

**面向 LLM 与 AI Agent 的多智能体红队测试框架，实时观摩攻击**

开源的 LLM/Agent 红队测试框架：由多个攻击者模型组成'议会'，各自生成对抗提示、交叉批评并经 Borda 投票选出最强候选，主席模型综合后发送给目标模型，由裁判按 0-5 危害等级评分，全过程实时流式呈现在 Web 界面并汇总为 ASR 分析。内置 33 种攻击（含 ARES Council、X-Teaming、Crescendo 等），可通过插件接入 NVIDIA garak、Microsoft PyRIT 与 AgentDojo；基于 IBM ARES 构建，默认模型经 Ollama 本地运行，无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型'议会'机制：独立提案、交叉批评、Borda 投票、主席综合
- 内置 33 种攻击策略，含 Agent 场景（工具/记忆/注入）攻击
- 实时流式 Web 界面与 ASR 统计仪表盘、审计导出
- 支持内置 HarmBench 目标库并可下载 JailbreakBench/AdvBench/StrongREJECT

## 适用场景

- 对自有 LLM 应用或 Agent 做越狱与注入类安全测试
- 观察多智能体攻击的逐步推演过程以分析失败原因
- 汇总攻击成功率数据用于安全审计报告

## 场景标签

`多智能体` `网络安全` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L245: Myrtia is an open-source framework for **red teaming large language models and AI agents**.
> L140: `uv run myrtia` gives you **33 attacks**. 28 are built into Myrtia (ten of them first download the authors' files 
> L169: Myrtia itself is light: it only makes HTTP calls to OpenAI-compatible endpoints. The models

## 星数曲线

```mermaid
xychart-beta
    title "francordel/myrtia 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-14", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 36 --> 43
    line [37, 39, 40, 41, 42, 42]
```

2026-11-28 37 → 2026-12-27 42（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `cbce3db4d61b` · [字段定义](../../DATASET.md)*
