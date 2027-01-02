# AYproject/XIAO-Robot-Lab

⭐ 172 · Kotlin · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/AYproject/XIAO-Robot-Lab) · [官网](https://github.com/AYproject/XIAO-Robot-Lab#start) · 组织维护 · 中文 README

**把闲置 Android 手机变成会看会说的桌面机器人**

开源 Android 应用（Kotlin/Jetpack Compose），将闲置 Android 8.0+ 手机变为桌面机器人 Spark：本地人脸跟踪、屏幕表情、语音识别与合成，通过 BLE 协议（单帧 ≤20 字节 ASCII、序列号确认、最多 8 步计划）驱动 XIAO ESP32-S3 底盘的轮子与机械臂；动作可由内置规则或云 LLM 规划，应用端校验计划与机器人能力上限。提供 APK 下载、web flasher 刷固件，支持自定义 BLE 底盘固件协议接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机本地人脸跟踪与表情、语音交互，BLE 控制轮子与机械臂
- LLM 输出的动作计划在应用端做参数与能力校验，STOP 直达机器人
- 预设 OpenAI/Gemini/Groq/DeepSeek，也支持 OpenAI 兼容端点与 Ollama
- 开放 BLE 帧协议，可给自有底盘（Arduino/nRF52）写固件接入

## 适用场景

- 把旧手机改造成桌面陪伴机器人
- 语音或对话控制桌面机器人的动作
- 低成本上手嵌入式 AI 具身项目

## 场景标签

`语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5:  Spark turns a spare Android phone into a desk pet — add an ESP32 to wave. Lightweight embodied AI using Bluetooth, 
> L50: |Open-ended chat and action planning|Select **Cloud LLM**, choose a provider, enter your key and check the model na
> L65: Say **“Give me a wave.”** The phone can match a built-in command or ask an LLM to propose a plan. Android checks ea

## 星数曲线

```mermaid
xychart-beta
    title "AYproject/XIAO-Robot-Lab 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 159 --> 173
    line [160, 170, 172, 172]
```

2026-12-30 160 → 2027-01-02 172（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `32937de54fcc` · [字段定义](../../DATASET.md)*
