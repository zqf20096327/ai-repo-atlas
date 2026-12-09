# apanariello4/merge-and-rebase

⭐ 43 · Python · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/apanariello4/merge-and-rebase) · 组织维护

**面向研究者的模型合并、task-vector 重定位与微调代码库**

用于视觉与文本模型的研究型代码库，覆盖微调、模型合并、task-vector 迁移与评测。托管 GradFix、TAK、DELTA、Theseus 四个方法的官方实现（分别发表于 ICLR 2026 与 ICML 2026），支持将 task vector 迁移到更宽/更深或不同架构的基座（含 Qwen decoder），提供 vision8/14/20 合并、alpha 搜索、超参搜索与 DINOv2 分类工作流；检查点通过 hf-hub 自动下载，附文档站、教程与配置参考。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托管 GradFix/TAK/DELTA/Theseus 四个方法的官方实现
- 支持 task-vector 跨基座迁移（Ariadne，含视觉与 Qwen decoder）
- 提供合并、rebasin、微调的配置化入口与 DINOv2 分类工作流
- 检查点经 hf-hub 引用自动下载，附带文档站与教程

## 适用场景

- 复现模型合并与 task arithmetic 的论文实验
- 把微调得到的 task vector 迁移到另一基座模型
- 对视觉模型做冻结骨干线性探测或联合微调后合并

## 场景标签

`微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: `merge-and-rebase` is a research codebase for fine-tuning, model merging, task-vector transport, and evaluation acro
> L34: python -m merge_and_rebase.eval.llm_rebase    --config configs/examples/qwen2.5_0.5b_to_1.5b_ariadne.json
> L72: - Rebasin: transport methods (Ariadne, THESEUS, BiCo, ...), depth change, vision and LLM entrypoints.

## 星数曲线

```mermaid
xychart-beta
    title "apanariello4/merge-and-rebase 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-22", "2026-11-25", "2026-12-04", "2026-12-09"]
    y-axis "stars" 39 --> 44
    line [40, 41, 42, 43, 43]
```

2026-11-10 40 → 2026-12-09 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `19713e10a7a4` · [字段定义](../../DATASET.md)*
