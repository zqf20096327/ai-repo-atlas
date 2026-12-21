# notef-neighbor/musedive-iphone

⭐ 145 · Swift · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/notef-neighbor/musedive-iphone) · 个人维护

**让 Muse agent 通过语音控制 iPhone 的桥接工具**

将 iPhone 与用户自己的 Muse agent 相连：附近一块 ESP32 开发板充当蓝牙鼠标与键盘，MuseDive 向 agent 提供屏幕截图与识别出的文本，agent 发出的输入指令经 ESP32 转化为点击、滑动与打字，实现语音操控手机应用；无需越狱。需 iPhone（iOS 27+）、带 BLE 的 ESP32、Mac 与 Xcode 完成首次构建配对，之后手机与开发板可脱离 Mac 运行。也可直接从 App Store 免费安装。项目自述为独立社区项目，与 Meta、Apple、M5Stack 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ESP32 作为蓝牙鼠标/键盘，将 agent 输入指令转化为手机操作
- 向 Muse VM 发送截图与识别文本作为 agent 感知来源
- App Store 免费安装，无需 Xcode 构建的正式渠道
- 提供固件网页刷写工具与 Windows 测试套件

## 适用场景

- 语音让 Muse 代为打开应用、点击、输入文字
- 免手动操控手机的无障碍使用场景
- 为 agent 准备一台隔离敏感数据的测试手机

## 场景标签

`语音 Agent` `GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L17: MuseDive connects your iPhone to your own Muse agent. A nearby ESP32 acts as a Bluetooth mouse and keyboard. You ne
> L76: Muse can request a screenshot and text recognized on the phone. MuseDive sends these to your Muse VM. The latest sc

## 星数曲线

```mermaid
xychart-beta
    title "notef-neighbor/musedive-iphone 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 139 --> 146
    line [140, 145]
```

2026-12-20 140 → 2026-12-21 145（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0c7eac445778` · [字段定义](../../DATASET.md)*
