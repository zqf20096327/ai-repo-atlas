# OpenSkyDrive/openskydrive

⭐ 117 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/OpenSkyDrive/openskydrive) · [官网](https://openskydrive.com) · 个人维护

**macOS 语音助手：看屏幕、对话并实时替你操作电脑**

以 Rust 编写的 macOS 开源语音助手，无聊天窗口与唤醒词：启动后直接对话，助手读取屏幕画面，实时模型返回语音与小命令语言（点击、拖拽、输入快捷键、屏幕绘图），逐行即时执行并回传截图继续对话。支持回声消除打断、Escape 双击急停、本地会话日志与密码窗口屏蔽等安全机制。需 macOS 14+ 与 OpenAI Realtime API 密钥，提供安装脚本与源码构建两条路径，项目自述处于早期实验阶段。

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

- 语音+屏幕画面输入，模型输出命令语言逐行即时执行为真实鼠标键盘事件
- 点击式覆盖层绘图（圆圈/箭头/标注）指向屏幕对象，支持放大识读小目标
- 多级急停：说话打断、Escape 双击、抓取鼠标即释放全部按键
- 密码管理器/钥匙串窗口前拒发命令并从截图中排除

## 适用场景

- 动口不动手地让 Mac 打开应用、搜索、输入回复
- 让助手圈出并解释屏幕上的设置项或报错信息
- 演示/教学场景下在暂停视频上画黑板讲解

## 场景标签

`GUI 自动化` `语音 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L18: OpenSkyDrive is an open-source voice assistant for macOS, written in Rust. There is no chat
> L55: |🎙️ **Listens and talks**|A live voice conversation, with echo cancellation so you can cut in while it is speaking.
> L173: 1. The app streams your microphone to a realtime voice model (OpenAI Realtime today; the

## 星数曲线

```mermaid
xychart-beta
    title "OpenSkyDrive/openskydrive 星数(近 12 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1 --> 127
    line [11, 80, 100, 106, 108, 111, 112, 113, 114, 116, 117, 117]
```

2026-12-18 11 → 2027-01-01 117（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `85f129bec855` · [字段定义](../../DATASET.md)*
