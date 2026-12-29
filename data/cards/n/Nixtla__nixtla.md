# Nixtla/nixtla

⭐ 4,073 · Jupyter Notebook · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Nixtla/nixtla) · [官网](https://www.nixtla.io/docs) · 组织维护

**面向开发者的时序预测与异常检测预训练模型 SDK 客户端**

TimeGPT 是用于时间序列预测与异常检测的预训练基础模型，本仓库为访问该模型的 Python SDK 客户端。开发者通过 NixtlaClient 调用 API 完成 forecast、cross_validation、finetune、异常检测等操作，支持外生变量、多序列、预测区间与不规则时间戳；长耗时任务可走异步 Job 提交。SDK 以 Apache 2.0 开源，但模型本身闭源，所有调用在服务端执行，需要 API key；另提供 Snowflake 环境内部署脚本与自有基础设施部署选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零样本推理：无需训练数据即可生成预测与检测异常
- 支持微调、自定义损失函数与外生变量
- 同步调用与异步 Job（jobs.cross_validation 等）两种执行方式
- Snowflake 环境内部署脚本，数据不出基础设施

## 适用场景

- 对零售、电力、金融、IoT 时序数据做零样本预测
- 对接入的时序数据流做在线异常检测
- 通过 cross_validation 与预测区间评估模型不确定性

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L14: **TimeGPT** is a production ready, generative pretrained transformer for time series. It's capable of accurately pr
> L217: TimeGPT itself is closed source. The SDK is a client: every forecasting and anomaly detection call is executed by 

## 星数曲线

```mermaid
xychart-beta
    title "Nixtla/nixtla 星数(近 17 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 4051 --> 4075
    line [4054, 4053, 4055, 4056, 4058, 4059, 4060, 4061, 4064, 4065, 4064, 4065, 4068, 4069, 4071, 4073, 4073]
```

2026-11-30 4,054 → 2026-12-29 4,073（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `284ec9d6b4a0` · [字段定义](../../DATASET.md)*
