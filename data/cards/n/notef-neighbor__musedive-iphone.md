# notef-neighbor/musedive-iphone

⭐ 154 · Swift · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/notef-neighbor/musedive-iphone) · 个人维护

**让 Muse 语音 agent 通过 ESP32 控制 iPhone 的桥接应用**

将 iPhone 连接到用户自己的 Muse agent：附近的 ESP32 开发板充当蓝牙鼠标与键盘，iPhone 端应用共享屏幕截图与识别文本给 Muse，由 agent 下达点击、滑动、输入等操作，无需越狱。设置需要一台 Mac（Xcode 构建、SDK token 配对），之后手机与开发板可脱离 Mac 运行；现已上架 App Store 提供免费下载。项目声明为独立社区项目，与 Meta、Apple、M5Stack 无关联，附故障排查与安全提示。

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

- ESP32 开发板作为蓝牙鼠标键盘向 iPhone 发送输入指令
- 通过 AssistiveTouch 快捷指令实现语音下达任务
- 支持源码构建（Xcode）与 App Store 安装两种途径
- 屏幕截图与文本识别内容发送至用户的 Muse VM

## 适用场景

- 用语音让 agent 在 iPhone 上打开应用、点按、滑动、输入文字
- 为 Muse agent 添加 iOS 设备控制能力
- 在测试机上体验 agent 操作手机的工作流

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L17: MuseDive connects your iPhone to your own Muse agent. A nearby ESP32 acts as a Bluetooth mouse and keyboard. You ne
> L76: Muse can request a screenshot and text recognized on the phone. MuseDive sends these to your Muse VM. The latest sc

## 星数曲线

```mermaid
xychart-beta
    title "notef-neighbor/musedive-iphone 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 139 --> 155
    line [140, 145, 154]
```

2026-12-20 140 → 2026-12-22 154（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `91917c58c6e4` · [字段定义](../../DATASET.md)*
