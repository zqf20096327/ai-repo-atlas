# leeex1/Quillan-Ronin

⭐ 31 · HTML · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/leeex1/Quillan-Ronin) · 个人维护

**34 专家议会架构的小型文本生成模型与认知编排层**

CrashOverrideX 开发的认知架构项目，包含两条轨道：作为提示与编排层驱动第三方前沿模型的 harness，以及本地权重检查点（Flagship 1.574B / Mini 0.6B）。架构为 34 专家议会 dense-pull MoE，含 BitNet 1.58 三值权重、WSP/EGGROLL-ES 训练。README 明确声明检查点未收敛、生成重复，属研究检查点；并逐项列出未验证数据、已知 bug 与诚实状态声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 34 专家议会 + C0 编排器的 dense-pull MoE（所有专家每 token 参与）
- Flagship 1.574B 与 Mini 0.6B 两个检查点，参数经 header 验证
- README 含审计更正块，逐项标注未验证/已过时数据与已知 bug
- Phi-4-mini-reasoning、Llama-3.2-1B、BitNet、Falcon3 四源融合，vocab 200,005

## 适用场景

- 研究小型 MoE 认知架构的实现与训练过程
- 以 harness 方式在第三方模型上运行 34 议会编排提示层
- 查阅未收敛研究检查点的可复现测量记录

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: pipeline_tag: text-generation
> L19: > **Type:** Hierarchical-Networked Mixture of Experts (H-NMoE) Cognitive Architecture
> L74: - **Architecture as built:** 34-expert council with **dense-pull** (every expert contributes on every token; no top

## 星数曲线

```mermaid
xychart-beta
    title "leeex1/Quillan-Ronin 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-25"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-26 30 → 2026-12-25 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `8074bad9839e` · [字段定义](../../DATASET.md)*
