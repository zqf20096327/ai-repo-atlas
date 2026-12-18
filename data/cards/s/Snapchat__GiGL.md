# Snapchat/GiGL

⭐ 89 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/Snapchat/GiGL) · [官网](https://snapchat.github.io/GiGL/) · 组织维护

**为开发者提供十亿级图神经网络的训练与推理库**

面向超大规模（十亿节点级）图的 GNN 训练与推理开源库，覆盖数据预处理与转换、模型训练、推理全流程，支持节点分类、链接预测等监督/无监督任务，架构按水平扩展设计。提供三种使用方式：Python 导入调用组件、命令行独立运行各模块、以及基于 local 或 Vertex AI（Kubeflow Pipelines）的流水线编排；任务需提供 Resource Config 与 Task Config 两类配置文件。测试体系含 lint、单元、集成与 GCP 端到端云集成测试，性能测试未对开源用户开放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持十亿规模图的 GNN 训练与推理，架构按水平扩展设计
- 三种使用方式：import gigl 调用、命令行独立运行、Vertex AI/Kubeflow 编排
- 云集成测试利用 Dataflow、Dataproc、Vertex AI 服务
- 附 KDD 2025 论文引用条目

## 适用场景

- 在十亿级图上训练节点分类或链接预测模型
- 将 GNN 训练组件接入现有 Python 工作流
- 通过 Vertex AI 编排端到端图机器学习流水线

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: GiGL is an open-source library for training and inference of Graph Neural Networks at very large (billion) scale.
> L52: To easily get started or incorporate GiGL into your existing workflows, you can simply `import gigl` and call the
> L81: GiGL also supports pipeline orchestration using different orchestrators. Currently supported include local, and Ver

## 星数曲线

```mermaid
xychart-beta
    title "Snapchat/GiGL 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-12-02", "2026-12-03", "2026-12-13", "2026-12-18"]
    y-axis "stars" 85 --> 90
    line [86, 87, 88, 89, 89]
```

2026-11-19 86 → 2026-12-18 89（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `730a51290920` · [字段定义](../../DATASET.md)*
