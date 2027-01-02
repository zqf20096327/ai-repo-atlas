# suoten/EdgeLiteGateway

⭐ 67 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/suoten/EdgeLiteGateway) · 个人维护 · 中文 README

**工业物联网边缘 AI 网关：协议采集加边缘推理**

面向工业物联网场景的开源边缘 AI 网关，基于 Python/FastAPI/Vue 构建。核心机制：13 种工业协议采集（Modbus/S7/OPC UA/MQTT 等）、ONNX Runtime 边缘推理、三个预设自学习模型（异常检测/趋势预测/动态阈值）、传感器 AI 与视觉 AI 双重确认、AI 结果联动规则引擎。数据留在本地，单次推理延迟 <100ms。Docker 一键部署，推荐 ≥2GB 内存；社区版移除视频驱动，视觉二次确认不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 13 种工业协议接入，含 5 类 PLC 与 OPC UA/DA
- ONNX Runtime 边缘推理，三个自学习预设模型与热更新加载
- 传感器 AI 异常触发摄像头视觉 AI 二次确认机制
- 内置 MCP Server，AI Agent 可查询设备实时状态

## 适用场景

- 工厂边缘节点统一采集多协议 PLC/传感器数据
- 在本地对设备数据做异常检测与趋势预测，不经云端
- 对接 ThingsBoard/IoTSharp 等北向平台
- 为 AI Agent 提供设备实时状态的查询接口

## 场景标签

`推理引擎` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L37: EdgeLite Gateway is an **open-source edge AI gateway** designed for industrial IoT scenarios. It's not a traditiona
> L200: - **ONNX Runtime Inference Engine**: Native `.onnx` model support, edge-side real-time inference, single-inference

## 星数曲线

```mermaid
xychart-beta
    title "suoten/EdgeLiteGateway 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-23", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 63 --> 69
    line [64, 66, 67, 66, 68, 68]
```

2026-12-03 64 → 2027-01-02 68（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `bb088f0c6720` · [字段定义](../../DATASET.md)*
