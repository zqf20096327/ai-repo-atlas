# OpenSkyDrive/openskydrive

⭐ 108 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/OpenSkyDrive/openskydrive) · [官网](https://openskydrive.com) · 个人维护

**macOS 语音助手：看屏幕、听指令、代为操作鼠标键盘**

Rust 编写的 macOS 开源语音助手，无聊天窗口、无唤醒词：启动后直接对话，助手截取屏幕画面交给实时语音模型，将模型返回的命令语言逐行执行为真实鼠标键盘事件、窗口操作和屏幕标注涂画，并每次执行后把截图和结果回传给模型继续推理。支持说话打断、Escape 双击急停、密码界面屏蔽与本地会话日志。当前仅接入 OpenAI Realtime API，按 API key 计费，项目自称处于早期实验阶段，非沙盒运行。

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

- 实时语音对话加屏幕视觉，命令到达即执行，边思考边操作
- 屏幕标注覆盖层：圈选、框选、箭头与文字，指向而非描述
- 命令语言可脱离模型手工驱动，用于测试输入与绘图代码
- 密码管理器等界面自动拒绝操作并从截图中排除

## 适用场景

- 语音指挥 Mac 打开应用、输入文字、完成界面操作
- 让助手指出并解释屏幕上的按钮或报错
- 通过绘图覆盖层边看视频边听讲解

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L18: OpenSkyDrive is an open-source voice assistant for macOS, written in Rust. There is no chat
> L57: |🖱️ **Uses the mouse and keyboard**|Clicks, drags, scrolls, types and presses shortcuts as real macOS events, one l
> L170: 1. The app streams your microphone to a realtime voice model (OpenAI Realtime today; the

## 星数曲线

```mermaid
xychart-beta
    title "OpenSkyDrive/openskydrive 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 117
    line [11, 80, 100, 106, 108]
```

2026-12-18 11 → 2026-12-22 108（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f63967f4da7b` · [字段定义](../../DATASET.md)*
