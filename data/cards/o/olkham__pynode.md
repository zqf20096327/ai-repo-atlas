# olkham/pynode

⭐ 54 · Python · MIT · 推送 2026-11-13 · [GitHub](https://github.com/olkham/pynode) · 个人维护

**Node-RED 风格的可视化工作流编辑器，Python 后端运行节点流**

用 Python 后端实现的类 Node-RED 可视化工作流系统：拖拽连接约 85 种内置节点（函数、MQTT/TCP/UDP/REST 网络节点、摄像头/视频输入、OpenCV 图像处理约 28 种、YOLO/ONNX 推理、跟踪与计数等监督节点），消息采用 payload/topic 结构与 Node-RED 兼容；工作流可导出为 JSON，提供 REST API、凭据加密存储、API key 鉴权与 Docker/GPU 部署方案。面向需要搭建视觉处理与消息流转管线的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 85 种内置节点，含 Vision、OpenCV、Supervision（跟踪/计数/区域）等类别
- Inference 节点支持 ONNX Runtime、Ultralytics 多后端并自动发现可用引擎
- 消息结构与 Node-RED 兼容，UDP/TCP 节点附可导入的 Node-RED 流程
- REST API、JSON 导入导出、API key 鉴权与凭据加密存储

## 适用场景

- 搭建摄像头 → YOLO 检测 → 过滤 → MQTT 告警的视觉流水线
- 用拖拽节点组合 OpenCV 图像处理流程
- 跨设备通过 UDP/TCP 桥接传输视频帧消息
- 部署带健康检查与日志的生产级工作流服务

## 场景标签

`工作流自动化` `图像视频处理` `目标检测` · 领域:效率与自动化

## 证据(README 行号)

> L3: A Node-RED-like visual workflow editor with a Python backend. Create workflows by connecting Python nodes that proce
> L34: |**Vision**|YOLO, Inference, Crop, Slice Image / Slice Collector, Draw Predictions, Class Map (relabel classes), Co

## 星数曲线

```mermaid
xychart-beta
    title "olkham/pynode 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-22", "2026-12-24"]
    y-axis "stars" 51 --> 55
    line [52, 53, 54, 54]
```

2026-11-25 52 → 2026-12-24 54（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `dde045260b81` · [字段定义](../../DATASET.md)*
