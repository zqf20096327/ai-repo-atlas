# lzsnolimit/ai-caller

⭐ 3 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/lzsnolimit/ai-caller) · 个人维护 · 中文 README

**把真实手机经蓝牙 HFP 接入 AI 语音代理，代打代接电话**

在 Mac 或树莓派上运行电话网关：Mac 用内置蓝牙控制器，Linux 用 BlueZ+PipeWire，把自己支持 HFP 的 iPhone/Android 手机变成网关的免提设备。AI worker 在通话与 OpenAI realtime 语音模型之间流式转发 24 kHz PCM，语音模型可委托后端模型做推理。Web 控制台（中英双语）管理配对、拨号任务、来电自动接听、实时转写监听与插话指令。同一时刻仅一路通话；API 与控制台无鉴权，需绑定 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 用手机自身 SIM 卡代拨电话并向对方通话
- 来电约 3 秒后自动接听并记录来电意图
- 通话中实时双向转写、浏览器旁听、可中途下发新指令
- 每个通话保存完整转写；默认不保存通话音频

## 适用场景

- 让 AI 替我打电话给餐厅预订座位
- 不便接听时由 AI 接入来电并记录对方来意
- 在本地网关上保留全部通话文字记录以备查

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L11: Connect a real mobile phone to an AI voice agent over Bluetooth hands-free (HFP). The AI can place calls for you an
> L13: A Mac (built-in Bluetooth controller) or a Linux computer such as a Raspberry Pi (BlueZ + PipeWire) acts as a Bluet
> L42: - The **AI worker** streams 24 kHz PCM between the call and the realtime voice model `gpt-live-1`. The voice model 

## 星数曲线

```mermaid
xychart-beta
    title "lzsnolimit/ai-caller 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `951b2b45d6e2` · [字段定义](../../DATASET.md)*
