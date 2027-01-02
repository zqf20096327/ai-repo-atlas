# metareflection/formal-disco

⭐ 16 · Python · 推送 2026-12-24 · [GitHub](https://github.com/metareflection/formal-disco) · [官网](https://arxiv.org/abs/2607.04631) · 组织维护

**用 LLM 工作者分布式生成形式化验证程序的研究框架**

Formal Disco 是一个分布式发现系统：LLM 驱动的三类工作者（Initiator/Fixer/Extender）通过共享 agenda（任务队列+对象库）协作生成、修复和扩展经形式化验证器（Dafny/Verus/Frama-C）检验的程序；每次 LLM 调用被记录为蒸馏样本，支持前沿模型蒸馏与基于熵最大化的自改进微调（默认 Qwen2.5-Coder-32B + LoRA）。面向研究人员复现论文实验、生成大规模已验证程序合成数据集。配置基于 Hydra，支持单机与集群分布式模式，数据集发布于 HuggingFace。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三类 LLM 工作者（Initiator/Fixer/Extender）通过共享 agenda 协作生成已验证程序
- 每次 LLM 调用记录为蒸馏样本，支持熵最大化筛选的迭代自改进微调
- 实例化于 Dafny、Verus（Rust）、Frama-C 三种验证语言并生成对应合成数据集
- 支持单机与跨集群分布式运行（可包装进 slurm 等作业调度器）

## 适用场景

- 复现论文中形式化验证程序的合成数据生成实验
- 为自己关注的验证语言扩展发现系统并生成数据集
- 用生成语料训练下游任务模型（断言修复、引理证明合成）
- 用自微调的开源模型替代前沿模型跑发现循环

## 场景标签

`微调` `代码生成` `科研工具` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: Formal Disco is a distributed system where LLM-based workers collaborate through a shared *agenda* (a task queue + o
> L15: One *run* of the system starts an agenda and schedules three classes of workers (Section 3.2 of the paper), each ba

## 星数曲线

```mermaid
xychart-beta
    title "metareflection/formal-disco 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-04 15 → 2027-01-02 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `a46da1bd44c7` · [字段定义](../../DATASET.md)*
