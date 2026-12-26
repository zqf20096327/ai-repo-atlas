# cameraui/camera.ui

⭐ 1,187 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/cameraui/camera.ui) · [官网](https://cameraui.com) · 个人维护

**自托管 IP 摄像头与 NVR 平台：统一管理摄像头、录像与检测**

本地优先的摄像头与 NVR 平台，将已有 IP 摄像头整合为一套自托管系统：通过 RTSP/ONVIF/HTTP 接入，提供实时查看、物体/人脸/声音检测、事件与全天候录像、时间轴回放与 MP4 导出。部分功能（AI 事件描述、自然语言搜索、推送通知等）需 Pro 版本。服务器运行于 macOS/Windows/Linux，支持 Docker、Proxmox 与 Home Assistant 应用；客户端覆盖桌面应用、浏览器、手机与 Apple TV。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 RTSP、ONVIF、HTTP 协议摄像头，支持 Reolink/Eufy/Ring 插件与网络自动发现
- 本地硬件上的物体、人脸与声音检测，支持区域、隐私遮罩与越线判定
- HomeKit、Home Assistant、MQTT 智能家居集成与图形化自动化编排
- Apple Silicon/Intel/NVIDIA/AMD/Coral/Hailo 硬件加速自动选择

## 适用场景

- 把自己已有的多品牌 IP 摄像头统一接入一个自托管系统
- 在本地硬件上做物体与人脸检测并按事件录像
- 通过 HomeKit 或 Home Assistant 把摄像头纳入智能家居自动化
- 在手机、桌面和 Apple TV 上远程查看家里摄像头

## 场景标签

`人脸识别` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L19: camera.ui is the local-first camera and NVR platform. It turns your IP cameras into one system on your own hardware
> L25: - **Detection on your own hardware** for objects, faces and sounds, with zones, privacy masks and line crossing.
> L35:  \* Requires camera.ui Pro.

## 星数曲线

```mermaid
xychart-beta
    title "cameraui/camera.ui 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1153 --> 1190
    line [1156, 1157, 1159, 1157, 1158, 1159, 1158, 1161, 1171, 1180, 1181, 1185, 1186, 1184, 1186, 1185, 1186, 1184, 1186, 1187]
```

2026-11-27 1,156 → 2026-12-26 1,187（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `21175df84958` · [字段定义](../../DATASET.md)*
