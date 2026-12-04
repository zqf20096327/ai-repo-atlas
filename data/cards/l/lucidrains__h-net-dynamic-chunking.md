# lucidrains/h-net-dynamic-chunking

⭐ 80 · Python · MIT · 推送 2026-11-05 · [GitHub](https://github.com/lucidrains/h-net-dynamic-chunking) · 个人维护

**给研究者提供 H-Net 动态分块的 PyTorch 实现**

实现 Hwang 等人（Carnegie Mellon）H-Net 论文中的动态分块机制，以 pip 包形式提供 Python 库。包含 DynamicSequenceChunker（支持 3 层层级结构）、HNet 包装器，以及带向量量化的分词用法；附 Enwik8 数据集上 2 层层级的训练示例脚本。引用列表涵盖动态分块、LeJEPA 自监督、层级潜在动作模型与 Next-Concept Modeling 等相关工作。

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

- 提供 DynamicSequenceChunker，支持多层层级结构配置
- 提供 HNet 包装器与带向量量化的分词用法
- 附 Enwik8 训练示例（pip install '.[examples]' 后运行 train.py）

## 适用场景

- 在序列建模任务中接入学习式分块机制替代固定分词
- 复现 H-Net 论文相关的层级序列建模实验
- 基于示例脚本在 Enwik8 上训练层级模型

## 场景标签

 · 领域:深度学习/序列建模

## 证据(README 行号)

> L5: Implementation of the dynamic chunking mechanism in H-net by Hwang et al. of Carnegie Mellon
> L17: from h_net_dynamic_chunking import DynamicSequenceChunker

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/h-net-dynamic-chunking 星数(近 4 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-13", "2026-12-04"]
    y-axis "stars" 79 --> 82
    line [80, 81, 80, 80]
```

2026-11-01 80 → 2026-12-04 80（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `60903002b76b` · [字段定义](../../DATASET.md)*
