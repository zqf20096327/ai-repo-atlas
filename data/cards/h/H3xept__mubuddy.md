# H3xept/mubuddy

⭐ 6 · HTML · MIT · 推送 2026-12-17 · [GitHub](https://github.com/H3xept/mubuddy) · 个人维护

**让 AI agent 通过蓝牙键鼠操控真实 iPhone 的软硬件套件**

由三部分组成：nRF52840 固件（板子以蓝牙鼠标键盘身份经 AssistiveTouch 配对 iPhone）、iOS app（捕获屏幕为 JPEG 帧并运行 agent 循环）、可 3D 打印的 TESSERA 载板。模型读取屏幕像素后从 tap/drag/type 等动作集中选择操作，支持三种控制方式；任意 OpenAI 兼容图像端点可作视觉模型。提供 simphone 模拟器可在无手机条件下测试。要求 iOS 18+、Xcode、nRF Connect SDK v3.4.3。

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

- 免越狱、免改动目标 app，经 AssistiveTouch 以 HID 外设身份操控手机
- 广播扩展捕获屏幕并以 JPEG over HTTP 提供，agent 只读像素
- 三种控制方法：纯视觉模型、模型+Jev 定位、Jev 按计划执行
- simphone 模拟器装置可在 Mac 上无硬件运行 agent 循环

## 适用场景

- 在真实 iPhone 上自动完成点按、输入、打开 app 等任务
- 无实体硬件时用 iOS 模拟器验证 agent 行为
- 自印外壳并组装 nRF52840 操控板

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  An AI agent that uses a real iPhone the way a person does: with a Bluetooth mouse and keyboard.
> L23: - **Three control methods.** A vision model can choose and aim each action alone, or hand the aim to a locator mode
> L49: Jev is TypeSafe's hosted choice model. Any OpenAI-compatible chat endpoint with image input can be the vision model

## 星数曲线

```mermaid
xychart-beta
    title "H3xept/mubuddy 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-19 5 → 2026-12-24 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c25b6a9ae298` · [字段定义](../../DATASET.md)*
