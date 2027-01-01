# Lumi-Family/lumi-voice

⭐ 39 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Lumi-Family/lumi-voice) · [官网](https://lumi-family.github.io/lumi-voice/) · 个人维护

**为 Home Assistant 用户打造的带圆形 AMOLED 屏的自制语音卫星终端**

基于 Waveshare ESP32-S3-Touch-AMOLED-1.75 硬件与 ESPHome 固件的开源语音助手设备，完全通过 Home Assistant 控制，无自有应用、账号或云服务。语音交互的识别/响应由 Home Assistant 完成，设备以天线灯光颜色与屏幕表情呈现状态；语音指令可控制家电、计时器、音乐、天气等，其中延迟动作需配合 AI 模型。安装分三步：浏览器刷写固件、连接 Wi-Fi、在 Home Assistant 中添加设备。另提供无显示屏 LED 灯环变体与可 3D 打印外壳。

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

- 提供 Waveshare ESP32-S3-Touch-AMOLED-1.75 的 ESPHome 固件
- 浏览器内刷写（Flash in your browser），无需 soldering
- 用天线灯光颜色（蓝/黄/绿/红）表达监听/思考/回答/失败状态
- 无显示屏 LED 灯环变体与可打印外壳

## 适用场景

- 给 Home Assistant 加一个语音控制入口
- 用语音设置计时器、播报门铃/洗衣机完成等事件
- 将设备待机屏幕用作时钟/表盘/环境读数显示

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L17: Lumi is a voice assistant you build yourself. You talk to him, and his face shows
> L118: 1. **Flash.** Connect the board via USB, open the
> L146: I built Lumi with Claude Code for my own home, and I'm happy if he moves in with you,

## 星数曲线

```mermaid
xychart-beta
    title "Lumi-Family/lumi-voice 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 34 --> 40
    line [35, 36, 39]
```

2026-12-30 35 → 2027-01-01 39（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5e1e92f91f1b` · [字段定义](../../DATASET.md)*
