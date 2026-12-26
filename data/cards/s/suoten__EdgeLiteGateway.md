# suoten/EdgeLiteGateway

⭐ 66 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/suoten/EdgeLiteGateway) · 个人维护 · 中文 README

**面向工业物联网的边缘 AI 网关：协议采集+本地推理**

Python 编写的开源边缘 AI 网关，覆盖 Modbus TCP/RTU、西门子 S7、三菱 MC、欧姆龙 FINS、OPC UA/DA、MQTT 等 13 种工业协议采集，内置 ONNX Runtime 推理引擎与 3 个自学习预设模型（异常检测/趋势预测/动态阈值），支持传感器 AI 与视觉 AI 双重确认、规则引擎联动、MCP Server 与模型热更新，北向对接 IoTSharp、ThingsBoard 等 6 类平台。数据本地留存，官方标称单次推理延迟低于 100ms、512MB 内存可运行。需 Docker 20.10+ 部署，提供在线演示环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 种工业协议统一接入，含 5 家 PLC 协议
- 内置 ONNX Runtime 推理引擎与 3 个自学习预设模型
- 传感器 AI 异常触发摄像头视觉 AI 二次确认
- MQTT 离线缓存：断网持久化 SQLite、恢复后重传

## 适用场景

- 把多协议 PLC/传感器数据统一采集到边缘网关
- 在边缘侧做设备异常检测与趋势预测而数据不出厂
- 传感器告警后调用摄像头做视觉复核以降低误报
- 对接 ThingsBoard/IoTSharp 等北向平台

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L37: EdgeLite Gateway is an **open-source edge AI gateway** designed for industrial IoT scenarios. It's not a traditiona
> L185: ### 🧠 Edge AI Inference Engine
> L189: - **ONNX Runtime Inference Engine**: Native `.onnx` model support, edge-side real-time inference, single-inference

## 星数曲线

```mermaid
xychart-beta
    title "suoten/EdgeLiteGateway 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 63 --> 68
    line [64, 66, 67, 66, 66]
```

2026-11-27 64 → 2026-12-26 66（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `5cd7d0f4d01d` · [字段定义](../../DATASET.md)*
