# OpenSkyDrive/openskydrive

⭐ 113 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/OpenSkyDrive/openskydrive) · [官网](https://openskydrive.com) · 个人维护

**macOS 语音助手：看屏幕、对话并代你操作鼠标键盘**

用 Rust 编写的 macOS 语音助手，无聊天窗口和唤醒词：启动后直接语音对话，应用截取主屏画面发给实时语音模型，模型以语音和小型命令语言（click/text/open/rect 等）回应，命令逐行即时执行为真实鼠标键盘事件并在透明覆盖层上绘图标注。依赖 OpenAI Realtime API 与 API key，会话按 key 计费，屏幕与麦克风音频会发送给模型提供方；明确声明处于早期实验阶段且控制真实输入设备，并非沙箱。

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

- 语音对话驱动屏幕操作：命令在模型输出时逐行即时执行
- 在屏幕上绘制圆圈、方框、箭头等点击穿透覆盖层进行指点
- 命令语言可脱离模型直接运行（osd run）用于测试
- 密码管理器前台时拒绝命令且其窗口不进入截图

## 适用场景

- 语音口述让助手打开应用、输入文字、点按界面元素
- 让助手圈出界面上某个设置的位置并口头解释
- 演示/教学场景：在暂停的视频上画黑板讲解

## 场景标签

`语音 Agent` `GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L18: OpenSkyDrive is an open-source voice assistant for macOS, written in Rust. There is no chat
> L173: 1. The app streams your microphone to a realtime voice model (OpenAI Realtime today; the
> L175: 2. The model replies with speech and with lines of a small command language, such as

## 星数曲线

```mermaid
xychart-beta
    title "OpenSkyDrive/openskydrive 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 1 --> 123
    line [11, 80, 100, 106, 108, 111, 112, 113]
```

2026-12-18 11 → 2026-12-26 113（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d36d160f79cd` · [字段定义](../../DATASET.md)*
