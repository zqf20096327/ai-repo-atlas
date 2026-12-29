# Open-Dev-Society/OpenSkydive

⭐ 4 · Swift · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/Open-Dev-Society/OpenSkydive) · [官网](https://openskydive.opendevsociety.org/) · 组织维护

**Mac 刘海区语音/文本桌面 AI 助手：本地 Whisper 转写与自然语言控制应用**

以原生 SwiftUI 编写的 macOS 助手，驻留在 Mac 摄像头刘海区，接受语音或文本指令以查找文本、输入字段、点击控件、标注屏幕或启动应用组。语音在本地经 Whisper 或系统语音转写；需要规划时调用用户选择的模型（Apple Intelligence、Ollama 或既有 AI 账户）。记忆、语音纠正字典与历史默认存于本机。要求 macOS 26+ 与 Apple silicon；预览版为 ad-hoc 签名、未经 Apple 公证，首启可能被系统阻止。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 Whisper Turbo（574 MB）语音转写，可边停顿边解码
- 本地屏幕操作：点击控件、输入、标注、屏幕笔记与卡片摘要
- 可选离线语音回复 Caramel-2 与本地 Swooplet 模型
- 记忆与语音纠正字典默认存于本机，可关闭学习

## 适用场景

- 用语音或文本指令控制 Mac 上的应用与窗口
- 保存常用应用组合并在日后一句话打开
- 为拼写易错的名字建立语音纠正词典
- 让模型在屏幕上标注、圈画或总结窗口内容

## 场景标签

`GUI 自动化` `AI 助手` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L20: **Teach your Mac how you speak.** Save a spelling correction, name a group of apps and open it tomorrow by voice or
> L28: OpenSkydive can open the browser and point to a uniquely labeled button locally. When a request needs context, it a

## 星数曲线

```mermaid
xychart-beta
    title "Open-Dev-Society/OpenSkydive 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-20 3 → 2026-12-29 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9cc593bc6995` · [字段定义](../../DATASET.md)*
