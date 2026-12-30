# francordel/myrtia

⭐ 42 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/francordel/myrtia) · [官网](https://myrtia.ai) · 个人维护

**对 LLM 与 AI agent 做多模型议事团红队测试的框架**

基于 IBM ARES 的开源红队测试框架：由多个攻击者模型组成议事团，独立提出对抗性提示、互相交叉批评、以 Borda 投票选出最优候选，主席模型综合后发送给目标模型，内循环裁判按 0–5 危害分级打分，并统计 ASR 分析与审计导出。共提供 33 种攻击（28 种内置，含 13 类策略），另以插件包适配 NVIDIA garak、Microsoft PyRIT 与 AgentDojo。通过 uv 或 Docker 安装，默认模型经 Ollama 本地运行，无需 API key，提供实时逐轮辩论的 Web 控制台。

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

- 多模型议事团机制：独立提案、交叉批评、Borda 投票、主席综合
- 33 种攻击，含 council、crescendo、tap、xteaming 及 agent 场景攻击
- 插件式适配 NVIDIA garak、Microsoft PyRIT、AgentDojo 攻击包
- 内置 HarmBench 目标，可下载 JailbreakBench/AdvBench/StrongREJECT 数据集

## 适用场景

- 为自家部署的 LLM 或 agent 做越狱与注入类红队测试
- 在 Web 控制台实时观看攻击模型议事团逐轮辩论过程
- 统计攻击成功率（ASR）并导出审计报告
- 用 garak/PyRIT 等框架的真实探针语料攻击目标模型

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L5: **Agent-native red teaming for large language models and AI agents.**
> L257: Myrtia is an open-source framework for **red teaming large language models and AI agents**.

## 星数曲线

```mermaid
xychart-beta
    title "francordel/myrtia 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-14", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-30"]
    y-axis "stars" 36 --> 43
    line [37, 39, 40, 41, 42, 42]
```

2026-12-01 37 → 2026-12-30 42（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3a447b4c643e` · [字段定义](../../DATASET.md)*
