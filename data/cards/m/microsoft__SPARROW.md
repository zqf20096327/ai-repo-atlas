# microsoft/SPARROW

⭐ 84 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/microsoft/SPARROW) · [官网](https://unlocked.microsoft.com/project-sparrow/) · 组织维护

**给生态研究者用的太阳能边缘 AI 生物多样性监测设备**

Microsoft AI for Good Lab 开发的太阳能供电边缘计算方案，通过相机陷阱、AudioMoth 声学记录仪与环境传感器采集生物多样性数据。在 Raspberry Pi 5 上以 ONNXRuntime 运行导出为 ONNX 的 PyTorch Wildlife 模型，执行图像与声学检测、物种分类和事件识别，数据经低轨卫星传输到云端或本地基础设施；离线时本地记录、恢复连接后自动同步。本仓库为 SPARROW 客户端，各服务以 Docker 与 Docker Compose 运行，README 提供 BOM 硬件清单与组装指南。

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

- 太阳能供电、电池监测与动态组件调度支持离网持续运行
- 在 Raspberry Pi 5 上以 ONNXRuntime 运行 PyTorch Wildlife 模型（ONNX 导出）
- 多模态传感：相机陷阱（最多 150 个摄像头）、AudioMoth 声学与 BME688 等环境传感器
- 低轨卫星（Starlink Mini）回传，离线时本地记录、恢复后自动同步

## 适用场景

- 在无电网偏远地区长期部署野生动物相机陷阱与声学监测
- 野外采集的生物多样性数据近实时回传给研究团队
- 按 BOM 清单自行组装太阳能边缘 AI 监测装置

## 场景标签

 · 领域:生态保护/物联网

## 证据(README 行号)

> L11: **SPARROW**, developed by **Microsoft's AI for Good Lab**, is an **AI-powered edge computing solution** designed to
> L26:  Runs optimized PyTorch Wildlife models (exported to ONNX) on a Raspberry Pi 5 via ONNXRuntime for real-time image 
> L37: All services run in **Docker** and are orchestrated with **Docker Compose**. 🐳

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/SPARROW 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 74 --> 85
    line [75, 76, 79, 80, 81, 82, 84, 84]
```

2026-12-02 75 → 2027-01-01 84（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `966ed166506c` · [字段定义](../../DATASET.md)*
