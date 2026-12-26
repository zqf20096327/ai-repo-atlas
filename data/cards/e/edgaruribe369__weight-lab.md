# edgaruribe369/weight-lab

⭐ 5 · HTML · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/edgaruribe369/weight-lab) · [官网](https://edgaruribe369.github.io/weight-lab/) · 个人维护

**个人研究者记录的模型权重合并/压缩/修复工具与小型定理集合**

围绕语言模型权重的实验集合：LoRA 与 16-bit 模型的无损合并工具、量化文件的检测与修复（如识别 4-bit 来源、检测压缩对挂载组件的影响）、服务中权重落地校验、Agent 记忆容量与检索的定律实验、编码 Agent 上下文与权限研究。每个项目附带工具、论文草稿与预登记实验（marks）并如实记录未达标项。作者为独立研究者，声明内容未经同行评审。程序采用 Apache 2.0，文本与论文采用 CC BY 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- fair-merge：带逐列放大因子的 LoRA 合并方法，目标保留被舍入丢失的训练
- birthday-test：仅从模型文件读取舍入痕迹，判断是否经过 4-bit 压缩
- Agent 记忆与编码 Agent 系列实验（crowd-law、notebook-or-search、two-yeses 等）
- 预登记实验方法：测试前写下成功标准，未达标的记录保留

## 适用场景

- 检查 LoRA 合并到 16-bit 模型时训练效果是否丢失
- 检测压缩后的模型文件是否影响已挂载的检测器或适配器
- 研究 Agent 记忆存储容量与检索策略的规模规律
- 评估编码 Agent 可自动执行命令的权限边界

## 场景标签

`微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **What can you do with the numbers inside a language model, without a data center?** Tools, small theorems and hones
> L93: Edgar Uribe, independent researcher. **Nothing here has been peer reviewed yet.** Corrections are welcome, and they

## 星数曲线

```mermaid
xychart-beta
    title "edgaruribe369/weight-lab 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-24 4 → 2026-12-26 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5feea5bdffba` · [字段定义](../../DATASET.md)*
