# tegridydev/abstract-agent

⭐ 32 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/tegridydev/abstract-agent) · 个人维护

**用本地模型生成并评审科研假设、标题与摘要的 Agent 工具**

面向科研探索的本地 AI Agent 工具：检索 arXiv、Semantic Scholar、PubMed 等学术来源，构建证据记录，由本地模型提出、评审并修订研究假设，写入最接近现有工作的查重后再产出提案（含标题与摘要）。每次运行保存检索结果、模型指标、警告与中间上下文供回溯。推理默认经本地 Ollama 完成，云模型需用户同意并产生警告。需 Python 3.11–3.14、uv 0.13.10+ 与 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多阶段流程：检索→证据卡片→提出/评审/修订→最近工作查重→保存提案
- 10 个学术检索适配器（arXiv、Semantic Scholar、PubMed、OpenAlex 等）
- 可为规划、生成、评审、写作分别指定不同模型
- 运行记录含证据、模型指标与警告，JSON + 文本双格式输出

## 适用场景

- 在不依赖云端的前提下探索科研课题的假设方向
- 回溯一次提案背后的检索结果与证据来源
- 按研究主题检索跨多个学术数据库的现有文献

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L6: Abstract Agent searches scholarly sources, builds an evidence record and asks local models to
> L7: propose and critique possible directions. It checks the closest prior art before writing a proposal.
> L26: The menu walks through the topic, models and run settings. You can use one model throughout

## 星数曲线

```mermaid
xychart-beta
    title "tegridydev/abstract-agent 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-11 32 → 2026-12-10 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1aec2d87d5d9` · [字段定义](../../DATASET.md)*
