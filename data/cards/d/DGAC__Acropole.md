# DGAC/Acropole

⭐ 33 · Python · AGPL-3.0 · 推送 2026-11-13 · [GitHub](https://github.com/DGAC/Acropole) · 组织维护

**从轨迹数据预测飞机燃油流量的 Python 库与 ONNX 模型**

acropole 提供基于 ONNX 的神经网络模型（由多机型 QAR 数据训练），从轨迹数据中的地速、高度与垂直速率预测飞机燃油流量（kg/s、kg/h 与累计 kg）。支持任意 narwhals 兼容的 DataFrame 后端（pandas/polars/pyarrow），按机型 typecode 分组计算，运行时仅依赖 numpy + narwhals + onnxruntime；另提供 acropole 命令行工具读取 CSV/parquet 并写回带燃油列的结果。采样率预期为 4 秒，不支持的机型输出 NaN。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ONNX 模型预测逐样本燃油流量（kg/s、kg/h、累计 kg）
- 支持 pandas/polars/pyarrow 等多种 DataFrame 后端，返回同类型帧
- 按 typecode 分机型的多机混合帧计算，含 numpy-only 快速路径
- 附带 acropole CLI：读取 CSV/parquet 并写回带燃油列的结果

## 适用场景

- 从 ADS-B 轨迹数据估计航班燃油消耗
- 为航空排放与环境影响研究计算逐样本燃油流量
- 批量处理混合机型的轨迹数据集并生成带燃油列的表格

## 场景标签

 · 领域:航空/交通管理/机器学习

## 证据(README 行号)

> L14: `acropole` predicts the **fuel flow of aircraft** (kg/s, kg/h and cumulative kg) from
> L15: trajectory data — groundspeed, altitude and vertical rate — using a portable **ONNX**
> L194: The Acropole model is a neural network trained on Quick Access Recorder (QAR) data from

## 星数曲线

```mermaid
xychart-beta
    title "DGAC/Acropole 星数(近 4 点)"
    x-axis ["2026-11-11", "2026-11-18", "2026-12-02", "2026-12-10"]
    y-axis "stars" 32 --> 35
    line [33, 34, 33, 33]
```

2026-11-11 33 → 2026-12-10 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b0bce5dd9d90` · [字段定义](../../DATASET.md)*
