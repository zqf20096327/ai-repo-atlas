# open4dfoundation/Open4D

⭐ 122 · C++ · MIT · 推送 2026-12-15 · [GitHub](https://github.com/open4dfoundation/Open4D) · [官网](https://open4dfoundation.github.io/) · 组织维护

**面向 XR/机器人等应用的 4D 空间数据处理开源平台**

Open4D 提供点云、网格、NeRF、Gaussian Splatting 等 3D/4D 表示的表示、压缩、处理、流式传输与渲染能力，定位为研究驱动平台，服务 XR、机器人、遥操作、数字孪生与自主系统应用。核心功能包括 4D 编解码器（默认 V-DMC 网格编解码）、可视化播放器、移动端体视频流式传输（按需与实时两种模式）、基于深度图的 4D 场景重建与序列几何对比工具。Python 3.10–3.13 下从源码安装，提供 player/usd/metrics/open3d/gaussians 等可选特性；V-DMC 编解码器需另行安装本地后端并接受许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持点云/网格/NeRF/Gaussian Splatting 的 4D 编解码（默认 V-DMC）
- 体视频流式传输：按需 HTTP 点播与实时发送/接收，含丢帧与队列策略
- 从深度序列重建 4D 场景，支持多相机与移动相机位姿
- 提供 player/usd/metrics/open3d/gaussians 可选安装特性与 Unity VR 播放系统

## 适用场景

- 压缩并传输网格/点云 4D 序列用于 XR 或遥操作
- 从相机深度流重建动态 4D 场景
- 浏览器或 VR 中播放体视频内容

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: and rendering of 4D spatial data. It supports diverse 3D/4D representations, including point clouds,
> L14: meshes, neural radiance fields (NeRFs), and Gaussian Splatting, and is designed to empower applications in XR,
> L22: - 4D Scene Reconstruction

## 星数曲线

```mermaid
xychart-beta
    title "open4dfoundation/Open4D 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-26", "2026-11-27", "2026-12-17"]
    y-axis "stars" 113 --> 122
    line [114, 116, 118, 121, 121]
```

2026-11-18 114 → 2026-12-17 121（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `68beac51a1ae` · [字段定义](../../DATASET.md)*
