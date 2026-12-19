# DanielOu1208/stardive

⭐ 368 · Swift · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/DanielOu1208/stardive) · 个人维护

**运行在 iPhone 上的语音 agent：实时操作手机界面**

Stardive 是运行在 iPhone 上的语音控制 agent：语音转写后，视觉模型读取屏幕截图与编号元素列表，输出 tap/type/open 等动作行并流式执行。支持句子未说完即启动、随时语音打断、高风险动作（发送/支付/删除）前三秒倒计时，Dynamic Island 显示状态。分发方式为下载 IPA 并自行签名，或从源码构建（需 Mac+Xcode）；动作模型经 OpenRouter 接入，语音输入可选 Soniox 或 Apple Speech，密钥存于手机 Keychain，无自有服务器。需 iOS 27+，标记为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音驱动 tap/type/swipe，动作行随模型流式输出即时执行
- 早启动与语音打断机制；高风险动作前 3 秒倒计时
- 动作模型与语音模型可在设置中独立选择（OpenRouter 目录/Soniox/Apple Speech）
- 提供商密钥仅存于 iPhone Keychain，无 Stardive 服务器

## 适用场景

- 语音让手机自动完成跨应用操作（计算、翻译、起草消息）
- 查看 Dynamic Island 了解听到与执行的实时状态
- 在手机端用视觉模型驱动 UI 自动化实验

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Stardive is a voice agent that runs on your iPhone. Tell it what you want to do and it taps, types and swipes acros
> L137: The speech recognizer turns your voice into instructions. The loop reads the screen through the runner (a screensh
> L137: The speech recognizer turns your voice into instructions. The loop reads the screen through the runner (a screensh

## 星数曲线

```mermaid
xychart-beta
    title "DanielOu1208/stardive 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 212 --> 382
    line [226, 368]
```

2026-12-18 226 → 2026-12-19 368（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b7c89cc4ac87` · [字段定义](../../DATASET.md)*
