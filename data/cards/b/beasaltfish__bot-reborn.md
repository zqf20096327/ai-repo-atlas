# beasaltfish/bot-reborn

⭐ 69 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/beasaltfish/bot-reborn) · [官网](https://bot-reborn.agentlenshq.com) · 个人维护 · 中文 README

**语音机器人工坊：配置大脑、接线并烧录 ESP32 身体**

本地 Node 服务器作为机器人的"大脑"，按角色（character）配置四层能力：语音转文本、聊天模型、文本转语音，以及可选的自托管反射决策模型。各层接受任意 OpenAI 兼容 provider，密钥保存在本地文件。配套浏览器接线模拟器支持零器件起步，含十个器件家族课程与十四个引导项目；管理页通过 WebUSB 写入固件、Wi-Fi 与角色 token，无需安装 ESP-IDF。macOS 已验证，Windows 未测试；实际固件仅实现麦克风、功放、屏幕、电机引脚与 MPU-6050。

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

- 四层架构（Ears/Mind/Voice/Reflex）各层独立配置 provider 与密钥
- 浏览器接线模拟器支持零器件起步与虚拟器件损耗
- WebUSB 一键写入固件与 Wi-Fi 配置，无需 ESP-IDF
- 密钥仅存本地 ~/.bot-reborn/，机器人端只持角色 token

## 适用场景

- 用 ESP32-S3 和面包板搭一个能对话的桌面伴侣
- 零器件先在浏览器模拟接线再采购零件
- 给玩具车加语音控制，反射模型约 200ms 响应动作指令

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L36: A small Node server on your computer is the brain. It hears, understands,
> L51: Ears, mind and voice take any OpenAI-compatible provider; the admin page ships
> L7: > **A brain you configure, and a workbench to build it on.** Turn an ESP32-S3 or

## 星数曲线

```mermaid
xychart-beta
    title "beasaltfish/bot-reborn 星数(近 15 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 37 --> 77
    line [40, 49, 55, 56, 58, 59, 62, 63, 67, 69, 74, 71, 72, 69, 69]
```

2026-11-08 40 → 2026-12-06 69（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4503f679e37b` · [字段定义](../../DATASET.md)*
