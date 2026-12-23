# arminfabritzek/WatchMyBirds

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/arminfabritzek/WatchMyBirds) · 个人维护

**观鸟爱好者：本地部署的鸟类实时检测与物种识别站**

把摄像头加树莓派或任意 Docker 主机变成自托管观鸟站：对视频流循环运行鸟类目标检测器，检测到的鸟再送入物种分类器（默认 iNaturalist 分类器，964 个鸟类分类单元，可选 WMB ONNX 模型），结果与原图存入本地 SQLite。浏览器中人工审核确认/纠正建议，可按地理位置与季节加权物种建议，提供活动统计、最佳照片排行、浏览器内更新与 USB 备份。检测与识别全部本地运行，无云账号。Pi 镜像自 v0.5.16 起未在 Pi 硬件上实测，仅在 Docker（含 arm64）中测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测+分类两级流水线，默认分类器覆盖 964 个鸟类分类单元
- Pi 镜像开机即用（手机设置 WiFi），或 git clone + docker compose 部署
- 人工审核队列、训练数据导出、Telegram/MQTT/Home Assistant 集成
- WebRTC 低延迟实况、ONVIF 发现、PTZ 与自动转向检测鸟

## 适用场景

- 在自家喂食器前记录来访鸟类并建立物种清单
- 后院生物多样性观察与长期野生动物监测
- 教学或生态科研项目中的低成本监测方案

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L36:  🐦 Spots and names birds A bird detector and a species classifier with 964 bird taxa watch the camera around the cl
> L169: In every detection cycle, an object detector looks for birds in the current
> L171: by default the iNaturalist

## 星数曲线

```mermaid
xychart-beta
    title "arminfabritzek/WatchMyBirds 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-06", "2026-12-10", "2026-12-18", "2026-12-23"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 32, 32]
```

2026-11-24 29 → 2026-12-23 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `74bea7e4eea0` · [字段定义](../../DATASET.md)*
