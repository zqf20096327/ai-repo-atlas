# DanielOu1208/stardive

⭐ 368 · Swift · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/DanielOu1208/stardive) · 个人维护

**在 iPhone 本机实时运行的语音操作代理**

Stardive 是运行在 iPhone 本机的语音代理：用户说出指令后，通过屏幕读取（截图+编号元素列表）交给视觉模型输出动作行（tap/type/open），经设备上的 runner 执行点击、输入与滑动，Dynamic Island 实时显示状态。语音流式转写由 Soniox 提供，模型经 OpenRouter 调用，密钥存于 Keychain，无 Stardive 自有服务器。需 Mac+Xcode 自行源码构建并用开发者签名安装，要求 iOS 27 及 Developer Mode，标注为实验性项目。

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

- 句子说了一半即开始执行，安全步骤先行，风险动作等待整句并有三秒倒计时
- 首动作延迟 0.3–0.5s，动作行随模型流式输出即时执行
- 支持语音打断，stop/home/scroll 等指令不经模型
- 无账号，使用用户自己的 Soniox 与 OpenRouter 密钥

## 适用场景

- 用语音直接操控 iPhone 打开应用、输入与操作界面
- 双手不便时通过语音完成手机操作
- 基于源码研究在设备端运行的语音 agent 架构

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: Stardive is a voice agent that operates an iPhone in real time, running on the phone itself. Say "open the calculat
> L89: Your speech streams to Soniox, which returns words as you say them. The loop reads the screen through the runner (a


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `24176ce098f1` · [字段定义](../../DATASET.md)*
