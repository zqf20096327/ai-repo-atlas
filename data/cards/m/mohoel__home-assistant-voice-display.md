# mohoel/home-assistant-voice-display

⭐ 34 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mohoel/home-assistant-voice-display) · [官网](https://mohoel.github.io/home-assistant-voice-display/) · 个人维护

**为 Waveshare AMOLED 圆屏制作 Home Assistant 语音卫星固件**

面向 Waveshare ESP32-S3-Touch-AMOLED-1.75 开发板的 ESPHome 固件，将设备变成 Home Assistant 语音卫星：圆屏实时显示监听/思考/回复状态，可选动画表情脸，另有 LED 环与雷达存在传感器的无屏变体。设备完全由 Home Assistant 控制，无自带 Web UI；语音请求由 HA 的 Assist pipeline 决定处理方式（本地 Whisper/Piper 或 Claude 等 LLM 对话代理），固件无需改动。通过浏览器 ESP Web Tools 刷写，后续更新在 HA 内一键完成。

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

- 圆屏按阶段显示状态：呼吸麦克风、波点、均衡器，可选动画表情脸
- 提供三种硬件变体：圆屏版、DevKit+LED 环版、加 LD2410C 雷达版
- 唤醒词、亮度、方向等均为 Home Assistant 实体，无需自建自动化
- 浏览器内 ESP Web Tools 刷写，Improv Wi-Fi 配网，更新走 HA Updates

## 适用场景

- 给 Home Assistant 智能家居添一块带显示屏的语音控制终端
- 想在语音助手上看到倾听/思考/回复状态而不只是灯环
- 自己焊接 DevKit + INMP441 + MAX98357A 组装语音卫星
- 需要雷达存在检测的语音入口设备

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L46: How a request is processed — fully local (Whisper, Piper) or via a
> L47: language model like Claude as the conversation agent — is decided entirely
> L48: by the Assist pipeline in
> L49: Home Assistant and needs no adjustment to the firmware.

## 星数曲线

```mermaid
xychart-beta
    title "mohoel/home-assistant-voice-display 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 28 --> 35
    line [29, 30, 32, 33, 34, 34]
```

2026-11-27 29 → 2026-12-26 34（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `38b287afb364` · [字段定义](../../DATASET.md)*
