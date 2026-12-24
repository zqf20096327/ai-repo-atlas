# mohoel/home-assistant-voice-display

⭐ 34 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mohoel/home-assistant-voice-display) · [官网](https://mohoel.github.io/home-assistant-voice-display/) · 个人维护

**带圆形 AMOLED 屏的 Home Assistant 语音卫星固件**

Lumi 是面向 Waveshare ESP32-S3-Touch-AMOLED-1.75 开发板的 ESPHome 固件，把设备变成 Home Assistant 的语音卫星：唤醒词监听、语音交互各阶段在圆形屏上以图标或可选动画表情呈现，另有五个待机页面与屏幕边缘倒计时环。全部控制经 Home Assistant 实体完成，无自带 Web UI 与云端；语音请求走 HA 的 Assist 管线，可配置为全本地（Whisper/Piper）或 LLM 对话代理。固件经浏览器 ESP Web Tools 刷写，后续更新在 HA 内一键完成。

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

- 浏览器内 ESP Web Tools 刷写，无需终端；后续更新经 HA Updates 一键安装
- 唤醒词本地（micro_wake_word）或经 Home Assistant，可按实体切换无需重启
- 自有德语唤醒词 Hey Lumi，另有 Okay Nabu/Hey Jarvis/Hey Mycroft
- 三种硬件变体：带屏 lumi、LED 环 lumi-devkit、加 LD2410C 存在传感器的 lumi-radar

## 适用场景

- 给 Home Assistant 智能家居加一个带屏幕的语音入口
- 在待机时当桌面时钟/表盘，定时器时显示倒计时环
- 用触屏单击/双击作为自动化触发事件

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L36: Lumi is controlled entirely through Home Assistant — no web UI of its own,
> L46: How a request is processed — fully local (Whisper, Piper) or via a
> L47: language model like Claude as the conversation agent — is decided entirely
> L48: by the Assist pipeline in
> L122: this README about the display, touch, and standby pages applies only to

## 星数曲线

```mermaid
xychart-beta
    title "mohoel/home-assistant-voice-display 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 27 --> 35
    line [28, 29, 30, 32, 33, 34]
```

2026-11-25 28 → 2026-12-24 34（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `10fb9fee15f3` · [字段定义](../../DATASET.md)*
