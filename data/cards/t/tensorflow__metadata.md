# tensorflow/metadata

⭐ 111 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/tensorflow/metadata) · 组织维护

**为 TensorFlow 机器学习训练提供标准元数据表示的 Python 库**

TensorFlow Metadata 定义用于 TensorFlow 模型训练的元数据标准序列化格式，包含三类内容：描述表格数据（如 tf.Examples）的 schema、数据集摘要统计集合、量化模型目标的问题声明。元数据可由人工编写或在输入数据分析时自动生成，供数据验证、探索与转换等工具读取。以 Python 包形式发布到 PyPI，是 TFX 生态中在工具间传递元数据的基础组件。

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

- 提供表格数据 schema 的标准序列化格式
- 支持数据集摘要统计的表示
- 提供量化模型目标的问题声明格式
- 可在数据验证、探索、转换工具间传递元数据

## 适用场景

- 在 TFX 流水线的数据验证与转换组件间传递 schema
- 记录训练数据集的统计摘要供下游工具读取
- 以标准格式声明模型的学习目标

## 场景标签

 · 领域:机器学习基础设施

## 证据(README 行号)

> L6: TensorFlow Metadata provides standard representations for metadata that are
> L15: The metadata may be produced by hand or automatically during input data
> L16: analysis, and may be consumed for data validation, exploration, and

## 星数曲线

```mermaid
xychart-beta
    title "tensorflow/metadata 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 110 --> 112
    line [111, 111]
```

2026-11-24 111 → 2026-12-23 111（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `326976a54cd2` · [字段定义](../../DATASET.md)*
