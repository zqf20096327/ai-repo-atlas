# 78/xiaozhi-esp32

⭐ 35,572 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/78/xiaozhi-esp32) · [官网](https://xiaozhi.me) · 组织维护 · 中文 README

**面向智能硬件的 ESP32 实时语音与多模态 AI 交互固件与协议实现**

该仓库是小智 AI 系统的官方开源 ESP32 硬件端参考实现与通信协议规范：设备端负责离线唤醒词检测、音频采集与 AEC、Opus 编码、屏幕表情、拍照与本地 MCP 外设控制，语音/视觉理解、LLM 生成与工具编排由云端完成。设备默认连接 xiaozhi.me，也可经 MQTT+UDP（生产默认）或 WebSocket（开发调试）接入自建服务器。固件可免开发环境直接烧录，开发需 ESP-IDF v6.0.1+，支持多芯片平台与 12 款以上开发板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线唤醒词（ESP-SR）、AEC 回声消除与 Opus 流式音频
- MQTT+UDP 加密音频流与 WebSocket 双通道通信协议
- 设备端 MCP 控制外设，云端 MCP 扩展大模型能力
- 支持 ESP32-C3/C5/C6/S3/S31/P4 多芯片与 41 种界面语言

## 适用场景

- 制作带屏幕表情的桌面语音陪伴机器人
- 制作可对话的毛绒玩具与互动故事机
- 在 AEC 硬件上实现全双工实时语音交互
- 通过 MCP 控制音量、LED、舵机等设备外设

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L16: **XiaoZhi AI** is a real-time voice and multimodal AI interaction system for smart hardware, uniting hardware termi
> L18: This repository (78/xiaozhi-esp32) is the system's **official open-source ESP32-family hardware reference implement
> L45: - Opus audio streaming with conventional streaming ASR + LLM + TTS pipelines and Realtime end-to-end voice models; 

## 星数曲线

```mermaid
xychart-beta
    title "78/xiaozhi-esp32 星数(近 6 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 35080 --> 35552
    line [35119, 35195, 35365, 35439, 35513, 35513]
```

2026-12-27 35,119 → 2027-01-02 35,513（+394）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `429b54527a28` · [字段定义](../../DATASET.md)*
