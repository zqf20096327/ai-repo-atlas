# francordel/myrtia

⭐ 39 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/francordel/myrtia) · [官网](https://myrtia.ai) · 个人维护

**面向 LLM 与 AI agent 的多智能体红队测试框架**

开源红队测试框架：编排一个攻击者模型委员会，各自提出对抗性提示、交叉批评并以 Borda 投票选出最强候选，由主席模型综合后发送给目标模型，内嵌 judge 按 0–5 危害等级打分， deliberation 全程实时流式显示并汇总 ASR 分析。提供 21 种攻击（17 种内置，含 ARES Council pack），支持通过插件适配器接入 NVIDIA garak 与 Microsoft PyRIT，内置 HarmBench 目标并可下载 JailbreakBench/AdvBench/StrongREJECT 数据集。安装依赖 uv 与 Ollama，默认模型本地运行无需 API key。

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

- 多智能体攻击委员会：propose → cross-critique → Borda vote → chairman synthesis
- 21 种攻击，含 ARES Council pack 及 garak/PyRIT 插件适配器
- web 控制台实时流式展示 deliberation，并输出 ASR 统计与审计导出
- 内置 HarmBench 目标库，可加装 JailbreakBench/AdvBench/StrongREJECT

## 适用场景

- 上线前对自有 LLM 应用做越狱与对抗攻击测试
- 可视化观察多智能体攻击的逐轮 deliberation 过程
- 统计对比不同攻击策略的攻击成功率（ASR）
- 在本地 Ollama 上无需 API key 即可运行红队流程

## 场景标签

`多智能体` `模型评测` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L240: Myrtia is an open-source framework for **red teaming large language models and AI agents**.
> L249: red teaming. Myrtia takes the same rigour but is built around **autonomous multi-agent

## 星数曲线

```mermaid
xychart-beta
    title "francordel/myrtia 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-14", "2026-12-18"]
    y-axis "stars" 36 --> 40
    line [37, 39, 39]
```

2026-11-19 37 → 2026-12-18 39（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `27e03004e3cc` · [字段定义](../../DATASET.md)*
