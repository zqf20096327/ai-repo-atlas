# TrevTron/rtl-ml

⭐ 253 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/TrevTron/rtl-ml) · 个人维护

**在 ARM 单板机上本地运行的 RTL-SDR 射频上下文分类实验项目**

接收类实验工程：从 RTL-SDR I/Q 采样中提取 17 个手工特征，用 Random Forest 对预选频率处的电台服务/捕获上下文做分类，全程在 ARM 单板机本地推理，无 GPU 与云端调用。V3 复现 V2 结果（160 个留出捕获中 155 个正确），并加入混杂控制实验、RadioML 2018.01A 探索性基准、证据清单与 complex128 精度修复。README 明确声明该分数仅描述单接收机、单次采集活动，不构成频率无关调制识别的证据；训练数据集托管于独立仓库，RadioML 数据集需自行获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 RTL-SDR I/Q 采样与 17 个手工特征的 Random Forest 射频上下文分类
- 本地运行于 ARM 单板机，无 GPU、无云端推理
- 包含混杂控制（频移/幅度缩放消融）与 RadioML 2018.01A 基准
- QEX 采集协议覆盖 8 个频段并记录增益与占用率观察

## 适用场景

- 在 ARM 单板机上复现射频上下文分类的完整审计流程
- 用 QEX 协议在多个频段采集并记录带证据清单的 IQ 数据
- 在 RadioML 2018.01A 上评估手工特征加树模型的方法

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: RTL-ML is a receive-only experiment in classifying radio **service/capture
> L14: handcrafted features and a Random Forest. It runs locally on an ARM single-board

## 星数曲线

```mermaid
xychart-beta
    title "TrevTron/rtl-ml 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-13", "2026-12-16", "2026-12-21"]
    y-axis "stars" 251 --> 255
    line [252, 253, 254, 253, 253]
```

2026-11-22 252 → 2026-12-21 253（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d65d8e124ee9` · [字段定义](../../DATASET.md)*
