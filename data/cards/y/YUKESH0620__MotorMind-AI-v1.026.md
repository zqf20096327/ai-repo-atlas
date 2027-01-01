# YUKESH0620/MotorMind-AI-v1.026

⭐ 10 · C++ · NOASSERTION · 推送 2026-04-14 · [GitHub](https://github.com/YUKESH0620/MotorMind-AI-v1.026) · 个人维护

**基于 ESP32 的电机实时健康监测与故障检测系统**

嵌入式 Edge AI 项目：ESP32 采集电机振动（ADXL345）、电流（ACS712）、温度（DS18B20）与 RPM（IR 传感器）数据，在设备端完成特征提取（RMS/均值/标准差）并用决策树分类器推断电机状态（正常/警告/故障），全部计算本地执行、不依赖云端。输出 Motor Health Index 与剩余使用寿命（RUL）估计，经 OLED/LCD/LED/蜂鸣器多级输出，并通过 Blynk 远程监控。文档披露面包板原型连接不稳、FFT 未完整实现等限制；采用 PolyForm 非商业许可。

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

- 多传感器融合：振动、电流、温度、RPM 实时采集
- ESP32 上直接部署决策树分类器做端侧推断（无云端依赖）
- Motor Health Index 与 RUL 估计支持预测性维护
- 多级输出（OLED/LCD/LED/蜂鸣器）+ Blynk 远程监控

## 适用场景

- 对工业电机做实时状态监测与故障预警
- 在无网络连接的环境下执行本地故障检测
- 学习 ESP32 + TinyML 边缘 AI 完整流水线的参考实现

## 场景标签

 · 领域:工业物联网/嵌入式监测

## 证据(README 行号)

> L7: MotorMind AI is an embedded Edge AI system designed for real-time monitoring and predictive fault detection of elect
> L19: * On-device inference using Edge AI (no cloud dependency)
> L105: * Model Type: Decision Tree Classifier

## 星数曲线

```mermaid
xychart-beta
    title "YUKESH0620/MotorMind-AI-v1.026 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `85f58d8f811f` · [字段定义](../../DATASET.md)*
