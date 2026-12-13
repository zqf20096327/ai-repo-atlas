# genielabs/HomeGenie

⭐ 461 · JavaScript · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/genielabs/HomeGenie) · [官网](https://homegenie.it) · 组织维护

**本地优先的开源智能家居自动化服务器，内置本地 Agentic AI**

面向家庭与楼宇自动化的开源自托管生态：包含 DIY 设备固件、后端服务与移动/平板应用，全部本地运行不依赖云端。设备控制通过 X10、Z-Wave、ZigBee、GPIO 等多协议驱动接入；自动化可用 Visual Editor 无代码搭建，或用 C#/JavaScript/Python 编写程序。AI 部分在本地服务器上运行 LLM 实现自然语言控制与自主推理，集成 YOLO 目标检测/分割/姿态估计于服务器、ESP32-CAM 与 IP 摄像头，并通过 Whisper/Piper 提供本地语音识别与合成。安装为 ZIP 解压即用，支持 systemd/Windows 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100% 本地运行 LLM 的自然语言控制与调度（Genie Commands）
- YOLO 系列（检测/实例分割/姿态估计）部署于服务器与 ESP32-CAM/IP 摄像头
- C#/JavaScript/Python 可编程 API 与可视化流程编辑器
- ZIP 解压即用，含内置 demo 配置与 90+ 语言 UI

## 适用场景

- 自托管家庭自动化中枢，接入 Z-Wave/ZigBee/X10 等设备
- 用本地摄像头做目标检测的家庭安防场景
- 离线语音助手控制家中设备，数据不出内网
- 在树莓派上搭建低功耗自动化服务器

## 场景标签

`语音 Agent` `语音识别` `目标检测` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: HomeGenie is an open-source, cloud-independent ecosystem for smart automation.
> L31: - **100% Local Agentic AI:** Run state-of-the-art LLMs directly on your HomeGenie
> L43: - **Multi-protocol Support:** Integrated drivers for X10, Z-Wave, ZigBee, GPIO, SPI,

## 星数曲线

```mermaid
xychart-beta
    title "genielabs/HomeGenie 星数(近 8 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-13"]
    y-axis "stars" 458 --> 462
    line [459, 460, 459, 460, 461, 460, 461, 461]
```

2026-11-14 459 → 2026-12-13 461（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `f755d2c2bd6e` · [字段定义](../../DATASET.md)*
