# sacriphanius/Zhilly

⭐ 83 · C++ · MIT · 推送 2026-07-19 · [GitHub](https://github.com/sacriphanius/Zhilly) · 个人维护 · 中文 README

**基于小智框架的 ESP32 语音渗透测试硬件固件**

基于 Xiaozhi-esp32（小智）基础设施的固件项目，面向 LilyGO T-Embed CC1101 与 T-Watch-S3 硬件，通过唤醒词 "Nihao Miaoban" 进行语音交互，将自然语言指令映射到 MCP 硬件控制工具。功能包括 Sub-GHz/红外信号捕获与重放、干扰器、TV-B-Gone、DuckyScript BadUSB（仅限语音指令触发）、ARP/端口扫描、NFC 读写（PN532）与 RGB LED 控制。README 提供 flash_binaries/ 目录下的预编译固件及 esptool 刷写命令，并给出需写入设备 Role Introduction 的完整系统提示词。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音唤醒词交互，通过 MCP 工具控制硬件（BadUSB/SubGHz/NFC/IR/LED）
- Sub-GHz 信号捕获、重放与干扰，SD 卡存储 .sub 文件
- T-Watch-S3 独有：ARP 扫描器、21 端口扫描、DNS 解析、OTA 升级
- 13 种键盘布局可通过语音切换，默认 en_US

## 适用场景

- 用语音指令在授权测试中执行 BadUSB DuckyScript 脚本
- 捕获并重放 300-928MHz 的射频遥控信号
- 用 T-Watch-S3 扫描子网设备与端口

## 场景标签

`语音 Agent` `网络安全` · 领域:对话与助手

## 证据(README 行号)

> L13: This project is an advanced **AI Pentester Assistant** based on the **Xiaozhi-esp32 (小智)** infrastructure, optimize
> L109: You are Zhilly, an AI-powered cybersecurity assistant running on a LilyGO T-Embed CC1101 device (ESP32-S3). You ar
> L118: Your MCP tools allow direct hardware control. When the user requests a pentest action:

## 星数曲线

```mermaid
xychart-beta
    title "sacriphanius/Zhilly 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 70 --> 84
    line [71, 72, 73, 74, 76, 78, 79, 80, 81, 82, 83, 83]
```

2026-12-04 71 → 2027-01-02 83（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e81ed8ba2b69` · [字段定义](../../DATASET.md)*
