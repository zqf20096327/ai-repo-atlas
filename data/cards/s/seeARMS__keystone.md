# seeARMS/keystone

⭐ 1,425 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/seeARMS/keystone) · [官网](https://keystone.armstr.ng) · 个人维护

**为 UniFi Protect 提供免费虚拟 AI Key/AI Port 的软件**

以软件形式替代 Ubiquiti 硬件 AI Key/AI Port：在自有电脑上运行开源模型，为 UniFi Protect 提供自然语言/照片搜索、事件描述、人脸与车牌识别，并通过可选虚拟 AI Port 让第三方 ONVIF 相机获得原生智能检测。采用 Home Assistant OS 应用、Docker Compose 或 Proxmox/Debian 安装脚本部署，以虚拟设备方式被 Protect 采纳。事件描述需另配 Ollama 或 API 视觉模型；不隶属 Ubiquiti，不含厂商固件与模型权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言与照片搜索，本地 CPU 运行无需额外配置
- 事件描述生成与多相机上下文共享（需 Ollama 或 API 视觉模型）
- 虚拟 AI Port 支持最多 10 路 ONVIF 相机接入 Protect 智能检测
- 人脸识别、车牌识别与语音转写均为本地处理，可选择性开启

## 适用场景

- 不想购买 Ubiquiti AI Key/Port 硬件，在自有主机上获得 Protect AI 功能
- 让 Reolink/Amcrest 等 ONVIF 相机在 Protect 中获得智能检测
- 在 Protect 原生搜索栏用一句话或参考照片查找录像
- 通过 Home Assistant/MQTT 接收事件描述做自动化

## 场景标签

`人脸识别` `语义搜索` `语音识别` `目标检测` · 领域:知识与检索

## 证据(README 行号)

> L3: **A free, virtual AI Key and AI Port for UniFi Protect.**
> L12: UniFi Protect's best AI features — plain-English search, detailed event descriptions, face and license plate recogn
> L16: **Works with both UniFi and third-party cameras.** UniFi cameras with smart detections (G4 and newer) get plain-Eng

## 星数曲线

```mermaid
xychart-beta
    title "seeARMS/keystone 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 479 --> 1511
    line [565, 1066, 1187, 1333, 1425]
```

2026-12-05 565 → 2026-12-10 1,425（+860）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `853cb30087de` · [字段定义](../../DATASET.md)*
