# OpenSkyDrive/openskydrive

⭐ 80 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/OpenSkyDrive/openskydrive) · [官网](openskydrive.com) · 组织维护

**macOS 语音助手：看屏幕、对话并代操作鼠标键盘**

用 Rust 编写的 macOS 语音助手，无聊天窗口与唤醒词，启动后以实时语音对话驱动。它把麦克风音频与主屏截图流式发给实时语音模型，模型以语音和小型命令语言回复，命令逐行即时执行为真实鼠标键盘事件，并可在透明覆盖层上绘制圆圈、箭头与标注指向屏幕位置。内置回声消除、屏幕截图刷新、视觉模型定位小目标、会话日志与安全限制（密码管理器前台拒执行、可随时打断）。依赖 OpenAI API key，会话按 key 计费，非沙箱运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音对话驱动：模型输出逐行即时执行为 macOS 真实输入事件
- 屏幕绘制覆盖层（圆圈/箭头/标注）与 zoom/find 视觉定位
- 回声消除、噪音暂停、双击 Escape 或抢鼠标即停
- 密码管理器/Keychain 前台拒执行并从截图中排除

## 适用场景

- 语音口述让 Mac 打开应用、输入文字、代点代操作
- 让助手圈出屏幕上某设置的位置并讲解
- 读屏辅助：放大识别小字并朗读

## 场景标签

`语音 Agent` `GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L18: OpenSkyDrive is an open-source voice assistant for macOS, written in Rust. There is no chat
> L123: 1. The app streams your microphone to a realtime voice model (OpenAI Realtime today; the
> L125: 2. The model replies with speech and with lines of a small command language, such as


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4c87bcd6a295` · [字段定义](../../DATASET.md)*
