# leeex1/Quillan-Ronin

⭐ 31 · HTML · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/leeex1/Quillan-Ronin) · 个人维护

**34 专家理事会架构的小型开源文本生成模型群（0.6B/1.47B）**

由 CrashOverrideX 开发的认知架构模型项目，包含两部分：一是可在第三方前沿模型上运行的提示编排层（34 专家理事会、9-Vector Prism），二是自有权重的小型模型群（Mini 0.6B、Flagship 1.47B），采用 dense-pull MoE（每 token 全部 34 专家参与）与 BitNet 1.58b 三值权重，由 Phi-4-mini-reasoning、Llama-3.2-1B、BitNet、Falcon3 四个捐赠模型融合而来。README 明确声明 v5.5 检查点未收敛、生成内容重复，属研究性质检查点。模型发布于 Hugging Face 与 Ollama Hub。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 34 专家理事会 + C0 编排器的 dense-pull MoE（无稀疏 top-k 路由）
- BitNet 1.58b 三值权重与 WSP/EGGROLL-ES 权重空间编程
- 四捐赠模型融合，200,005 词联合词表
- 提供 Track A/B 双轨区分的基准说明与可复现性章节

## 适用场景

- 本地运行小型实验性文本生成模型
- 研究 dense-pull MoE 与三值权重架构
- 在前沿模型上叠加 34 理事会提示编排层

## 场景标签

`提示工程` `模型量化` · 领域:Agent 开发

## 证据(README 行号)

> L3: pipeline_tag: text-generation
> L15: > **Type:** Hierarchical-Networked Mixture of Experts (H-NMoE) Cognitive Architecture
> L24: - Council: C0 QUILLAN orchestrator + C1-C34 expert personas. Dense-pull MoE — all experts every token, no sparse to

## 星数曲线

```mermaid
xychart-beta
    title "leeex1/Quillan-Ronin 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-10", "2026-12-21"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-22 30 → 2026-12-21 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4f4c49e5bc54` · [字段定义](../../DATASET.md)*
