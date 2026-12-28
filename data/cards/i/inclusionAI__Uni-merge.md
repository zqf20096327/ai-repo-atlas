# inclusionAI/Uni-merge

⭐ 47 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/inclusionAI/Uni-merge) · [官网](https://www.inclusion-ai.org/Uni-merge/) · 组织维护

**免训练模型合并工具包：将多个 LLM/MLLM 专家融合为单模型**

Uni-merge 是一个开源、免训练的模型合并工具包，通过单一 CLI 提供来自 PMB、SMB、EMPP 三类后端的 17 种合并方法，包括自研的 CalibFlow、CADS-Flow 与 ModuleFit。支持文本与多模态专家合并，可通过 JSON 参数范围文件自定义各张量处理方式，输出兼容 Hugging Face 的 safetensors 检查点，并留存审计与执行记录。配套发布 MergeBench-VL 基准（12 个专家模型、18+7 基准）、已合并的 Domain-Mix 与 General 系列检查点，以及一个 Auto-Merge Agent（SKILL.md + 免答案校准数据构建）。面向研究与部署场景的开发者和科研人员。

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

- 单一 CLI 运行 17 种合并方法（PMB/SMB/EMPP 三后端）
- 自研 CalibFlow、CADS-Flow、ModuleFit 算法已开源集成
- 输出兼容 Hugging Face 的 safetensors 检查点与合并审计记录
- 配套 MergeBench-VL 基准与每专家校准/验证数据集

## 适用场景

- 将多个领域专家模型合并为一个免推理开销的模型
- 在相同专家与数据上对比不同模型合并方法
- 为多模态专家合并准备免答案校准数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L25: **Standing on the shoulders of open-source giants**, **Uni-merge** is an open-source, training-free model merging t
> L137: - **17 merging methods** — Run CalibFlow, CADS-Flow, ModuleFit, and other methods across PMB, SMB, and EMPP from o
> L222: MergeBench-VL releases **12 task-specific specialist checkpoints** fine-tuned from two multimodal foundation backb

## 星数曲线

```mermaid
xychart-beta
    title "inclusionAI/Uni-merge 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 0 --> 51
    line [3, 30, 38, 47]
```

2026-12-25 3 → 2026-12-28 47（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `e5bb38d1fe4e` · [字段定义](../../DATASET.md)*
