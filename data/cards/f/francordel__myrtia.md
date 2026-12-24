# francordel/myrtia

⭐ 41 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/francordel/myrtia) · [官网](https://myrtia.ai) · 个人维护

**给安全测试者的 LLM 红队框架：多模型议会协作攻击目标**

面向 LLM 与 AI agent 的开源红队框架，基于 IBM ARES 构建。核心机制：多个攻击者模型组成议会，各自提出对抗性提示、交叉批判、Borda 投票选出最强候选，主席模型综合后发给目标模型，内置 judge 按 0-5 危害量表评分。提供 22 种攻击（含 garak/PyRIT 插件包）、实时逐回合 Web 界面与 ASR 统计分析。默认攻击与判分模型经 Ollama 本地运行，无需 API key；各角色可指向不同 OpenAI 兼容端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多智能体攻击议会：提出→交叉批判→Borda 投票→主席综合
- 22 种攻击策略，含 garak 与 PyRIT 可选插件包
- 逐回合实时流式 Web 界面与 ASR 分析仪表盘
- 默认经 Ollama 本地运行，无需 API key

## 适用场景

- 对自部署的 LLM 或 agent 做越狱攻击测试并统计 ASR
- 为红队评测补充 JailbreakBench、AdvBench 等目标数据集
- 在本地或 GPU 服务器上搭建多模型对抗评测环境

## 场景标签

`多智能体` `模型评测` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Agent-native red teaming for large language models and AI agents.**
> L240: Myrtia is an open-source framework for **red teaming large language models and AI agents**.
> L246: up into Attack Success Rate (ASR) analytics.

## 星数曲线

```mermaid
xychart-beta
    title "francordel/myrtia 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-14", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 36 --> 42
    line [37, 39, 40, 41, 41]
```

2026-11-25 37 → 2026-12-24 41（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6931b97ed9c9` · [字段定义](../../DATASET.md)*
