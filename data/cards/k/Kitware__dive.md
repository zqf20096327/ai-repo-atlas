# Kitware/dive

⭐ 111 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Kitware/dive) · [官网](https://kitware.github.io/dive) · 组织维护

**给研究人员提供视频/图像标注与 CV 算法运行的数据管理平台**

DIVE 是一个 Web 界面，用于数据管理、视频与静态图像标注，并可运行 VIAME 仓库中的部分算法。标注功能覆盖单帧框/多边形/线条、多帧边界框轨迹插值、可自定义文本/数值/多选属性标签，并自动转码以支持多数视频格式。架构为 Girder 5 + Girder Worker + Docker（MongoDB、RabbitMQ、Redis），前端为 Vue 3，默认模式启用 GPU worker 以支持 VIAME 流水线与训练，也提供 CPU-only 模式；输入为视频文件或图像序列，可附带 CSV 标注，输出为含检测结果的 CSV 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持视频与图像序列标注，含多帧轨迹插值
- 与 VIAME 计算机视觉分析工具深度集成，可运行流水线与训练
- 提供 GPU 与 CPU-only 两种 Docker Compose 部署模式
- 输入可附带 CSV 标注，运行算法后输出检测结果 CSV

## 适用场景

- 对水下/海洋生物等视频数据做目标检测标注
- 部署本地标注服务器供团队进行图像序列标注
- 运行 VIAME 算法流水线生成检测 CSV 结果

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: DIVE is a web interface for performing data management, video annotation, and running a portion of the algorithms st
> L11: * deep integration with VIAME computer vision analysis tools
> L37: * **Default mode (GPU-enabled):** starts the web stack, the standard worker, and GPU workers (`girder_worker_pipeli

## 星数曲线

```mermaid
xychart-beta
    title "Kitware/dive 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 110 --> 112
    line [111, 111]
```

2026-11-19 111 → 2026-12-18 111（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `259e7371d41e` · [字段定义](../../DATASET.md)*
