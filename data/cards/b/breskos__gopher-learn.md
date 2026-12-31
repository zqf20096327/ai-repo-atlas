# breskos/gopher-learn

⭐ 15 · Go · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/breskos/gopher-learn) · 个人维护

**纯 Go 无依赖的表格与流数据机器学习库**

用纯 Go 标准库实现的机器学习库，覆盖梯度提升树、线性/逻辑回归、多层感知机、k-means、PCA、Hoeffding 在线树与 Half-Space 异常检测。auto.Fit 从原始 CSV 记录自动做列编码、模型竞选与交叉验证选型，支持时序折叠、类别权重、概率校准与决策阈值设定，并提供 TreeSHAP/置换重要度解释、ONNX 导入导出、流式在线学习服务（延迟反馈、影子模型回滚）与 CLI 工具。面向需要在 Go 服务或小型设备内嵌模型的开发者，无 GPU、无深度学习。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从原始 CSV 记录自动编码、模型竞选与选型，输出解释性报告
- 流式在线学习：test-then-train、概念漂移检测（ADWIN/Page-Hinkley）与带自动回滚的生产服务
- ONNX 导出与从 PyTorch/scikit-learn/LightGBM/XGBoost 导入
- float32 二进制模型支持嵌入式设备与 WebAssembly 运行

## 适用场景

- 在 Go 服务里从 CSV 训练分类/回归模型并直接预测
- 流数据场景下做持续学习与概念漂移监测
- 把训练好的模型部署到 ARM/RISC-V 小型设备上推理
- 信用卡欺诈等类别不平衡任务上做校准与阈值调优

## 场景标签

 · 领域:机器学习/通用 ML 库

## 证据(README 行号)

> L10: Machine learning for tabular data and streams in pure Go, with no dependencies outside the standard library: from r
> L12: - Automatic model choice from raw records: dates, durations, yes/no, formatted numbers, levels, tag lists and numbe
> L20: - Online learning for streams: test-then-train evaluation, bounded memory and concept drift detection (ADWIN, Page-

## 星数曲线

```mermaid
xychart-beta
    title "breskos/gopher-learn 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-19", "2026-12-26", "2026-12-31"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-01 13 → 2026-12-31 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `517acaa03aed` · [字段定义](../../DATASET.md)*
