# cameraui/camera.ui

⭐ 1,192 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/cameraui/camera.ui) · [官网](https://cameraui.com) · 个人维护

**本地优先的摄像头与 NVR 平台，整合多品牌 IP 摄像头**

camera.ui 将用户已有的 IP 摄像头整合为一套运行在自有硬件上的系统，提供实时画面、物体/人脸/声音检测、全天候或事件触发录制、MP4 导出、推送通知与远程访问。服务器支持 macOS、Windows、Linux，可通过 Docker、Proxmox 或 Home Assistant 应用运行；客户端覆盖桌面应用、浏览器、手机与 Apple TV。部分功能（如 Episodes 的 AI 描述、视频片段推送通知）标注需 camera.ui Pro。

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

- 支持 RTSP、ONVIF、HTTP 协议接入，含 Reolink/Eufy/Ring 插件与自动发现
- 在本地硬件上检测物体、人脸和声音，支持区域、隐私遮罩与越线检测
- 硬件加速覆盖 Apple Silicon、Intel、NVIDIA、AMD、Coral、Hailo，自动选择
- 通过 HomeKit、Home Assistant 和 MQTT 接入智能家居

## 适用场景

- 把家里多品牌 IP 摄像头统一到一个本地 NVR 系统
- 在本地硬件上做物体/人脸检测并按事件录制
- 接入 HomeKit 或 Home Assistant 做家庭自动化联动

## 场景标签

`人脸识别` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L19: camera.ui is the local-first camera and NVR platform. It turns your IP cameras into one system on your own hardware
> L25: - **Detection on your own hardware** for objects, faces and sounds, with zones, privacy masks and line crossing.

## 星数曲线

```mermaid
xychart-beta
    title "cameraui/camera.ui 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1155 --> 1194
    line [1158, 1159, 1158, 1161, 1171, 1180, 1181, 1185, 1186, 1184, 1186, 1185, 1186, 1184, 1186, 1187, 1188, 1189, 1190, 1189, 1191, 1191]
```

2026-12-04 1,158 → 2027-01-02 1,191（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b60f2caa1656` · [字段定义](../../DATASET.md)*
