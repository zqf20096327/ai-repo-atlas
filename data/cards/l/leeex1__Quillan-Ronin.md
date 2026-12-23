# leeex1/Quillan-Ronin

⭐ 31 · HTML · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/leeex1/Quillan-Ronin) · 个人维护

**小型 MoE 认知架构语言模型（0.6B/1.574B）研究检查点**

Quillan-Ronin 是 CrashOverrideX 开发的文本生成模型仓库，提供 Mini 0.6B 与 Flagship 1.574B 两个检查点及 Dragon 变体。架构为 34 专家 council + C0 编排器、dense-pull MoE（每 token 全专家参与）、BitNet 1.58b 三值权重，由 Phi-4-mini-reasoning、Llama-3.2-1B、BitNet、Falcon3 四个捐赠模型融合而成。README 区分两条评测轨：认知 harness 套在第三方前沿模型上的结果（Track A）与自有权重结果（Track B）。v5.5 检查点声明为 pipeline-done 但未收敛（Flagship PPL 39.2），生成目前重复，属研究检查点而非成品聊天模型；上下文上限 4096。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 34 专家 dense-pull council + C0 编排器，每 token 全专家参与，无 top-k 路由
- BitNet 1.58b 三值权重与四捐赠模型融合（200,005 词表）
- Mini 0.6B 与 Flagship 1.574B 检查点经头文件核验，结构前向冒烟通过
- README 含审计更正块，标注未收敛与未验证数字

## 适用场景

- 研究小型 MoE/三值权重架构的实验检查点
- 通过 Ollama Hub 加载运行该模型系列
- 在本地权重上运行 Quillan 认知 harness 做提示编排实验

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: pipeline_tag: text-generation
> L24: - Council: C0 QUILLAN orchestrator + C1-C34 expert personas. Dense-pull MoE — all experts every token, no sparse to

## 星数曲线

```mermaid
xychart-beta
    title "leeex1/Quillan-Ronin 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-10", "2026-12-23"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-24 30 → 2026-12-23 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e76eecf87b86` · [字段定义](../../DATASET.md)*
