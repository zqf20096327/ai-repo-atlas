# OpenSkyDrive/openskydrive

⭐ 111 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/OpenSkyDrive/openskydrive) · [官网](https://openskydrive.com) · 个人维护

**macOS 语音助手：听你说话并实时操作屏幕**

用 Rust 编写的开源 macOS 语音助手：无聊天窗口与唤醒词，启动后通过语音对话让助手看屏幕、说话回应，并实时移动指针、敲键盘、在屏幕上画圈标注。机制上麦克风音频流接入 OpenAI Realtime 语音模型，模型输出小型命令语言逐行即时执行为 macOS 事件，每次执行后回传截图与新界面报告；支持 Escape 双击/抢鼠标等即时中止手段与本地会话日志。限制：仅支持 macOS 14+，需 OpenAI API key，运行时屏幕与麦克风音频发送给模型服务商。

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

- 语音对话驱动的实时屏幕操作（点击、拖拽、输入、快捷键）
- 点击穿透式屏幕绘图覆盖层，圈画并标注目标位置
- 小型命令语言可脱离模型手工驱动，用于测试与自动化
- 密码管理器/钥匙串访问窗口自动屏蔽与批量中止保护

## 适用场景

- 说一句话让助手打开应用、搜索并填写内容
- 询问界面上某项设置在哪里，助手圈出并讲解
- 让助手演示棋步、打游戏或边画板边解释视频内容
- 在打开的文档里口述让助手直接代写内容

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: OpenSkyDrive is an open-source voice assistant for macOS, written in Rust. There is no chat
> L57: |🖱️ **Uses the mouse and keyboard**|Clicks, drags, scrolls, types and presses shortcuts as real macOS events, one l
> L171: 1. The app streams your microphone to a realtime voice model (OpenAI Realtime today; the

## 星数曲线

```mermaid
xychart-beta
    title "OpenSkyDrive/openskydrive 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1 --> 121
    line [11, 80, 100, 106, 108, 111]
```

2026-12-18 11 → 2026-12-23 111（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a37b8bc8bfde` · [字段定义](../../DATASET.md)*
