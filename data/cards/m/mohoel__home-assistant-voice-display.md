# mohoel/home-assistant-voice-display

⭐ 34 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mohoel/home-assistant-voice-display) · [官网](https://mohoel.github.io/home-assistant-voice-display/) · 个人维护

**Home Assistant 语音卫星固件：ESP32 圆形 AMOLED 屏显示语音状态**

为 Waveshare ESP32-S3-Touch-AMOLED-1.75 开发的 ESPHome 固件，把 Home Assistant 语音卫星的听/处理/回复状态以图标和可选动画表情显示在 466×466 圆形触摸屏上。完全通过 Home Assistant 控制，无自带 Web UI；唤醒词本地识别（micro_wake_word）或由 HA 处理，语音处理管线（本地 Whisper/Piper 或 Claude 等对话代理）由 HA Assist pipeline 决定，固件无需调整。另提供无屏 LED 环和带雷达存在传感器的变体，浏览器内即可刷写固件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固件内置德语唤醒词 "Hey Lumi"，并支持 Okay Nabu/Hey Jarvis/Hey Mycroft
- 听/处理/回复各阶段以颜色编码元素与可选动画表情显示
- 三种硬件变体：AMOLED 屏版、LED 环版、带 LD2410C 雷达存在传感器版
- 固件更新通过 Home Assistant 设备更新页面一键安装

## 适用场景

- 给 Home Assistant 语音助手加一块能显示听/答状态的桌面设备
- 用语音控制灯光、查询测量值并设置可见倒计时的计时器
- 自制 3D 打印外壳的语音卫星摆件

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L46: How a request is processed — fully local (Whisper, Piper) or via a
> L36: Lumi is controlled entirely through Home Assistant — no web UI of its own,

## 星数曲线

```mermaid
xychart-beta
    title "mohoel/home-assistant-voice-display 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-27"]
    y-axis "stars" 28 --> 35
    line [29, 30, 32, 33, 34, 34]
```

2026-11-28 29 → 2026-12-27 34（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8311eaf36ed1` · [字段定义](../../DATASET.md)*
