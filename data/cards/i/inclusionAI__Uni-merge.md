# inclusionAI/Uni-merge

⭐ 30 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/inclusionAI/Uni-merge) · [官网](https://www.inclusion-ai.org/Uni-merge/) · 组织维护 · 中文 README

**给开发者的免训练 LLM/MLLM 模型合并工具包**

Uni-merge 是一个开源、免训练的模型合并工具包，将多个通用与垂直领域专家模型融合为一个可部署模型，宣称零重训练、零推理开销。工具箱提供 17 种合并方法（含自研 CalibFlow、CADS-Flow、ModuleFit），通过统一 CLI 在 PMB/SMB/EMPP 三类后端上运行，支持文本与多模态专家合并及参数作用域自定义配置文件，合并产物为 Hugging Face 兼容的 safetensors 检查点并保留审计记录。另提供发布检查点系列与 MergeBench-VL 评测基准。要求 Linux、Python 3.10–3.12 与 CUDA 12.x 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 种合并方法经统一 CLI 运行（PMB/SMB/EMPP 后端）
- 自研 CalibFlow、CADS-Flow、ModuleFit 等免训练合并算法
- LLM 与 MLLM 合并，文本更新不进入视觉层
- 34 个预置参数作用域配置文件与合并审计记录

## 适用场景

- 把多个领域专家模型融合成一个可部署模型而不重新训练
- 在 MergeBench-VL 基准上复现和比较合并方法
- 为多模态专家合并自定义各层的参数处理方式
- 通过 Auto-Merge Agent 自动发现专家并准备校准数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L25: **Standing on the shoulders of open-source giants**, **Uni-merge** is an open-source, training-free model merging t
> L128: - **17 merging methods** — Run CalibFlow, CADS-Flow, ModuleFit, and other methods across PMB, SMB, and EMPP from o
> L230: |**OS & Python**|Linux (Ubuntu 20.04/22.04+), **Python 3.10–3.12** (3.12 recommended)|Standard CUDA Linux environm

## 星数曲线

```mermaid
xychart-beta
    title "inclusionAI/Uni-merge 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 1 --> 32
    line [3, 30]
```

2026-12-25 3 → 2026-12-26 30（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b9eff8552358` · [字段定义](../../DATASET.md)*
