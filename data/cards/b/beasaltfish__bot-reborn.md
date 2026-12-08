# beasaltfish/bot-reborn

⭐ 69 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/beasaltfish/bot-reborn) · [官网](https://bot-reborn.agentlenshq.com) · 个人维护 · 中文 README

**为 DIY 语音机器人配置 AI 大脑并烧录 ESP32 的工作台**

在本地运行一个 Node 服务作为机器人的"大脑"，负责语音识别、对话与语音合成；每个机器人是一个数据化的"角色"，分 Ears（语音转文本）、Mind（聊天模型+人设）、Voice（文本转语音）、Reflex（可选本地决策模型）四层，均可接任意 OpenAI 兼容 provider，密钥存于本地文件。附带浏览器内接线模拟器（10 类器件、14 个引导项目）与固件烧录流程（无需安装 ESP-IDF）。硬件路径需要 ESP32-S3 开发板与麦克风、功放、屏幕等元件；macOS 已验证，Windows 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层架构（识别/聊天/合成/反射），每层可配独立 OpenAI 兼容 provider
- 浏览器接线模拟器支持 10 类器件、双语五级课程与 14 个引导项目
- Chrome/Edge 经 WebUSB 写入固件、Wi-Fi 与角色 token，无需 ESP-IDF
- 自带示例反射模型权重（0.8B，GGUF）与命令数据集

## 适用场景

- 不买元件先在浏览器里模拟接线学习 ESP32 电路
- 在面包板上搭一个能对话的桌面伴侣或宠物
- 给玩具车加语音指令控制（反射模型约 200ms 响应）
- 为 ESP32 语音项目配置和管理多个 AI 角色与密钥

## 场景标签

`语音 Agent` `语音识别` `语音合成` `教程课程` · 领域:对话与助手

## 证据(README 行号)

> L36: A small Node server on your computer is the brain. It hears, understands,
> L51: Ears, mind and voice take any OpenAI-compatible provider; the admin page ships
> L7: > **A brain you configure, and a workbench to build it on.** Turn an ESP32-S3 or

## 星数曲线

```mermaid
xychart-beta
    title "beasaltfish/bot-reborn 星数(近 15 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-08"]
    y-axis "stars" 37 --> 77
    line [40, 49, 55, 56, 58, 59, 62, 63, 67, 69, 74, 71, 72, 69, 69]
```

2026-11-08 40 → 2026-12-08 69（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7dc56fbc9848` · [字段定义](../../DATASET.md)*
