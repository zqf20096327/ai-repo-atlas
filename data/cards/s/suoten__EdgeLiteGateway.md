# suoten/EdgeLiteGateway

⭐ 66 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/suoten/EdgeLiteGateway) · 个人维护 · 中文 README

**工业物联网边缘 AI 网关：采集+边缘推理+视觉二次确认**

面向工业 IoT 场景的开源边缘 AI 网关，以 Python/FastAPI 实现后端、Vue 实现前端。功能覆盖 13 种工业协议采集（Modbus、S7、MC、FINS、CIP/PCCC、OPC UA/DA、MQTT、Webhook、ONVIF 等）、6 种北向平台对接、规则引擎与视频联动。AI 部分内置 ONNX Runtime 推理引擎与 3 个自学习预设模型（异常检测/趋势预测/动态阈值），采用传感器 AI 异常→调用摄像头→视觉 AI 二次确认的流程，支持模型热重载与 MCP Server。Docker 部署，声明可在 512MB 内存运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 种工业协议统一采集，6 种北向平台对接
- ONNX Runtime 边缘推理，3 个自学习预设模型（异常检测/趋势预测/动态阈值）
- 传感器 AI + 视觉 AI 双重确认告警机制
- MCP Server 供 AI Agent 查询实时设备状态

## 适用场景

- 工厂多协议 PLC/传感器设备的统一采集与边缘告警
- 断网环境下数据本地缓存并在恢复后重传
- 传感器告警用摄像头视觉 AI 做二次确认降噪
- AI Agent 通过 MCP 查询产线设备实时状态

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L37: EdgeLite Gateway is an **open-source edge AI gateway** designed for industrial IoT scenarios. It's not a traditiona
> L189: - **ONNX Runtime Inference Engine**: Native `.onnx` model support, edge-side real-time inference, single-inference

## 星数曲线

```mermaid
xychart-beta
    title "suoten/EdgeLiteGateway 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-19", "2026-12-22"]
    y-axis "stars" 63 --> 67
    line [64, 66, 66]
```

2026-11-23 64 → 2026-12-22 66（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a744f9207ade` · [字段定义](../../DATASET.md)*
