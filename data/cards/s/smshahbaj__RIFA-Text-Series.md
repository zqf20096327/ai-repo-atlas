# smshahbaj/RIFA-Text-Series

⭐ 10 · MIT · 推送 2026-09-19 · [GitHub](https://github.com/smshahbaj/RIFA-Text-Series) · [官网](https://huggingface.co/collections/smshahbaj/rifa-text-series) · 个人维护

**面向边缘与低配设备的 0.5B–3B 开放权重小型语言模型系列**

RIFA Text Series 是一个小型语言模型家族，权重发布在 Hugging Face，GitHub 仓库仅作为文档与示例入口，不存储权重。系列含 5 个模型：Nano 0.5B（通用文本）、CODE 0.6B（代码补全）、Edge 0.6B（端侧/CPU 文本生成）、FLASH 1.7B（均衡对话）、PRO 3B（系列内最高质量），MIT 许可并提供 DOI 与引用条目。运行方式为 transformers 加载权重，仓库附带列模型与聊天示例脚本。README 未描述训练流程或基础设施。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个尺寸分级的开放权重模型（0.5B–3B），MIT 许可
- 含代码补全与端侧/CPU 友好两个专用变体
- transformers 快速加载代码与可运行示例脚本
- 按使用需求（内存/代码/对话质量）给出模型选择表

## 适用场景

- 在低内存或 CPU 设备上运行文本生成
- IDE 或脚本中的小型代码补全助手
- 交互式聊天场景按质量需求选不同尺寸模型
- 原型开发阶段快速加载小型模型试验

## 场景标签

 · 领域:语言模型/模型发布

## 证据(README 行号)

> L5: A **family of small language models** for text and code — open weights on Hugging Face, documentation hub on GitHub.
> L26: |**Rifa-Nano**|0.5B|Ultra-small general text|Prototyping, edge devices, lowest memory footprint|`smshahbaj/Rifa-Nan
> L29: |**RIFA-FLASH**|1.7B|Balanced speed and quality|Interactive chat and general tasks with better quality than Nano/Ed

## 星数曲线

```mermaid
xychart-beta
    title "smshahbaj/RIFA-Text-Series 星数(近 2 点)"
    x-axis ["2026-11-01", "2026-12-25"]
    y-axis "stars" 7 --> 11
    line [8, 10]
```

2026-11-01 8 → 2026-12-25 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `da98992e5860` · [字段定义](../../DATASET.md)*
