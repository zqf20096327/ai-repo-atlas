# mohoel/home-assistant-voice-display

⭐ 34 · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mohoel/home-assistant-voice-display) · [官网](https://mohoel.github.io/home-assistant-voice-display/) · 个人维护

**Home Assistant 语音卫星固件：带圆形 AMOLED 屏的语音交互终端**

面向 Waveshare ESP32-S3-Touch-AMOLED-1.75 开发板的 ESPHome 固件，将语音助手状态（聆听、思考、回复）以图标与可选动画脸形式呈现在 466×466 圆形触摸屏上。设备完全通过 Home Assistant 控制，无自有 Web UI 与云服务；语音处理管线（本地 Whisper/Piper 或 Claude 等语言模型）由 HA 的 Assist pipeline 决定，固件无需调整。浏览器内通过 ESP Web Tools 刷写，后续更新在 HA 内一键完成。德语启发式识别仅匹配德语回复文本。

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

- 唤醒词本地（micro_wake_word）或经 Home Assistant，可按实体切换
- 聆听/思考/回复状态以颜色编码元素与可选动画脸显示
- 计时器以屏幕边缘圆环倒计时，事件同步至 Home Assistant
- 浏览器内刷写，后续固件更新经 HA Updates 一键安装

## 适用场景

- 搭建带屏显反馈的 Home Assistant 本地语音终端
- 自定义语音控制的自动化触发（单击/双击事件）
- 带德语唤醒词 Hey Lumi 的德语区家庭语音助手

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: ESPHome firmware for the **Waveshare ESP32-S3-Touch-AMOLED-1.75**: a round
> L34: Lumi is controlled entirely through Home Assistant — no web UI of its own,
> L44: How a request is processed — fully local (Whisper, Piper) or via a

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7d727f6321e3` · [字段定义](../../DATASET.md)*
