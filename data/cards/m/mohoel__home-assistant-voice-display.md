# mohoel/home-assistant-voice-display

⭐ 32 · MIT · 推送 2026-11-14 · [GitHub](https://github.com/mohoel/home-assistant-voice-display) · [官网](https://mohoel.github.io/home-assistant-voice-display/) · 个人维护

**为 ESP32 圆屏板卡提供带表情显示的 Home Assistant 语音卫星固件**

面向 Waveshare ESP32-S3-Touch-AMOLED-1.75 板卡的 ESPHome 固件：把 466×466 圆形 AMOLED 触屏做成 Home Assistant 语音卫星，用屏幕元素与可选动画脸展示监听/思考/回复状态。唤醒词本地运行（含自带的德语 Hey Lumi 模型）；语音处理管线完全由 Home Assistant Assist 决定，可走本地 Whisper/Piper 或 Claude 等语言模型，固件无需改动。设备无自有 Web UI、无云、无 App，通过浏览器 ESP Web Tools 刷写，后续更新在 HA 内一键完成。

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

- 监听/思考/回复各阶段以颜色元素与动画脸在屏幕呈现
- 德语本地唤醒词 Hey Lumi，设备端完全本地运行
- 全部设置（方向/亮度/唤醒词/静音等）均为 Home Assistant 实体
- 浏览器直接刷写（ESP Web Tools），OTA 更新经 HA Updates 完成

## 适用场景

- 在桌面放一个带表情的语音卫星控制智能家居
- 德语环境下用 Hey Lumi 唤醒词做本地语音交互
- 通过 HA 实体把设备事件接入自定义自动化

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: **A Home Assistant Voice Satellite with a face.**
> L43: How a request is processed — fully local (Whisper, Piper) or via a
> L44: language model like Claude as the conversation agent — is decided entirely

## 星数曲线

```mermaid
xychart-beta
    title "mohoel/home-assistant-voice-display 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 27 --> 33
    line [28, 29, 30, 32, 32]
```

2026-11-21 28 → 2026-12-20 32（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `050fafc42371` · [字段定义](../../DATASET.md)*
