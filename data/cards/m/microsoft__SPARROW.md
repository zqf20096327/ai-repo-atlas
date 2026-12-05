# microsoft/SPARROW

⭐ 76 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/microsoft/SPARROW) · [官网](https://unlocked.microsoft.com/project-sparrow/) · 组织维护

**面向野外生物多样性监测的太阳能边缘 AI 采集设备**

由 Microsoft AI for Good Lab 开发的边缘计算方案：太阳能供电设备集成相机陷阱、声学监测与环境传感器，在 Raspberry Pi 5 上通过 ONNXRuntime 运行导出为 ONNX 的 PyTorch Wildlife 模型，进行实时图像与声学检测、物种分类与事件识别；数据经低轨卫星传输至云端或本地基础设施，离线时本地记录并在恢复连接后同步。本仓库为 SPARROW 客户端，数据采集、推理、电源管理、遥测与安全传输等服务以 Docker Compose 编排运行。硬件需按官方 BOM 自行组装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模态感知：相机陷阱、声学监测与环境传感器集成
- Raspberry Pi 5 上以 ONNXRuntime 运行 ONNX 格式野生动物模型
- 太阳能供电与电池健康管理，支持离网连续运行
- 低轨卫星连接云端，离线时本地记录并自动同步

## 适用场景

- 在偏远无电网区域部署野生动物监测站
- 长期采集图像与声学的生物多样性数据
- 需要近实时回传野外观测数据的研究项目

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L26:  Runs optimized PyTorch Wildlife models (exported to ONNX) on a Raspberry Pi 5 via ONNXRuntime for real-time image 
> L35: Data collection, on-device inference, power management, telemetry, and secure transmission.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/SPARROW 星数(近 9 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-14", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 68 --> 77
    line [70, 71, 69, 71, 72, 73, 75, 76, 76]
```

2026-11-01 70 → 2026-12-05 76（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3126da8ba86c` · [字段定义](../../DATASET.md)*
