# RoboticWorx/PolyCast5

⭐ 25 · C · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/RoboticWorx/PolyCast5) · [官网](https://www.polycast5.com) · 个人维护

**ESP32 多功能无线遥控器固件，控制红外/蓝牙/LoRa 设备**

面向 ESP32-C5 硬件的开源固件，将设备变为通用无线遥控多工具：控制智能插座（LoRa+AES 加密）、模拟蓝牙 HID 键盘执行自动输入脚本、嗅探 Wi-Fi 网络信息、录制/重放红外信号、接入 Meshtastic/MeshCore LoRa 网状通信、离线密码管理、内置游戏与工具，支持 OTA 升级。AI 相关功能包括云端 API 驱动的语音键盘和 AI 数据包分析工具。固件基于 FreeRTOS 任务架构与 LVGL UI，用 C 语言在 ESP-IDF 上构建，需打补丁方可编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 蓝牙 HID 自动输入脚本引擎与媒体遥控模式
- Wi-Fi 嗅探并支持 AI 数据包分析输出 .md 报告
- LoRa 加密插座控制与 Meshtastic/MeshCore 网状通信
- 红外原始波形学习与多虚拟遥控器管理

## 适用场景

- 用红外与蓝牙遥控电视、空调等家电设备
- 在无互联网环境下通过 LoRa 网状网络通信
- 以语音指令经 AI 解释后控制电脑或手机
- 嗅探并分析周边 Wi-Fi 网络的安全信息

## 场景标签

 · 领域:IoT/嵌入式硬件

## 证据(README 行号)

> L11: PolyCast5 is a open-source multi-tool wireless remote that you can use to control outlets, custom devices, bluetoot
> L32:  * Sniff network data and beacon frames to view active network users, RSSI, security details (WPA2/WPA3/OWE, PMF, W
> L69:  * `ai` - Runs `ai_task`: records from the I2S MEMS microphone, sends audio and prompts to a cloud AI API for speec

## 星数曲线

```mermaid
xychart-beta
    title "RoboticWorx/PolyCast5 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-22", "2026-12-24"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-25 24 → 2026-12-24 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fc3315f5a3d6` · [字段定义](../../DATASET.md)*
