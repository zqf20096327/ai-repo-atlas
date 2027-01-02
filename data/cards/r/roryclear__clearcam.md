# roryclear/clearcam

⭐ 3,039 · Python · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/roryclear/clearcam) · [官网](https://clearcam.org) · 个人维护

**为任意 RTSP 监控摄像头添加目标检测、追踪、通知与搜索的自托管 NVR**

自托管的服务端程序：读取 RTSP 摄像头视频流，运行 YOLOv9 目标检测与追踪，生成事件片段并提供自然语言搜索与 OCR 文本搜索（基于 CLIP），支持向手机推送通知与 AI 摘要。通过 Python 从源码运行，浏览器访问 Web UI 配置；支持 Web Push 浏览器通知，也可对接 Home Assistant、Pushover、N8N 等外部通知渠道。另提供 iOS/Android 应用，附带 Clearcam Premium 付费服务用于远程查看与端到端加密推送。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 RTSP 摄像头流并运行目标检测、追踪与事件片段生成
- 自然语言搜索事件与 OCR 文本搜索
- 支持 Web Push 浏览器通知及 Home Assistant/Pushover/N8N 自定义通知渠道
- 提供 iOS 与 Android 应用，Premium 服务支持远程查看与端到端加密

## 适用场景

- 把已有的 RTSP 摄像头接入自托管 NVR 并检测人员/物体事件
- 用自然语言搜索历史监控事件
- 在手机上接收检测事件的通知与片段

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: # clearcam: Add object detection, tracking, mobile notifications, AI summaries, and search to any security camera.
> L49: ## run NVR + inference in python from source
> L54: - use DEV=AMD / DEV=NV python3.12 clearcam.py if your CPU is being used instead of your GPU

## 星数曲线

```mermaid
xychart-beta
    title "roryclear/clearcam 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2922 --> 3048
    line [2932, 2933, 2940, 2968, 2972, 2983, 2986, 2989, 2996, 2997, 3000, 3003, 3009, 3011, 3014, 3012, 3015, 3019, 3022, 3024, 3026, 3027, 3033, 3034, 3038, 3038]
```

2026-12-04 2,932 → 2027-01-02 3,038（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a8a1ccb00970` · [字段定义](../../DATASET.md)*
