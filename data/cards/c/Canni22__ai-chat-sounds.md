# Canni22/ai-chat-sounds

⭐ 3 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Canni22/ai-chat-sounds) · [官网](https://canni22.github.io/ai-chat-sounds/) · 个人维护

**给 AI 聊天界面提供状态提示音效的 Web/React 库**

npm 分发的音效套件，覆盖发送、思考、流式输出、工具调用、审批、错误、语音回合等 26 个提示音，分 Soft/Bright 两种风格，全部由代码合成（WAV，44.1 kHz 单声道）。提供 createChatSounds 播放器 API 与 React 绑定，支持服务端渲染。默认关闭，由用户开启；内置无障碍规则：循环自动停止、音量分级限流、配合屏幕阅读器 live region、尊重系统减弱动态设置。另附 Claude Code 插件可将音效集成进应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 个提示音覆盖 AI 聊天全流程状态（发送/思考/流式/工具/审批/语音/错误）
- 默认关闭，用户开启后偏好保存在 localStorage
- 全部音效由代码确定性合成，无采样无录音无 AI 音频模型
- 内置 WCAG 对齐的无障碍机制：循环限时、限流、live region 通知

## 适用场景

- 为 AI 聊天或 agent 界面加上状态提示音
- 通过 Claude Code 插件自动把音效集成到应用
- 在游戏或原型中直接使用 WAV 音效文件

## 场景标签

 · 领域:前端 UI 组件/音效设计

## 证据(README 行号)

> L5: Sound cues for AI chat interfaces: send, thinking, streaming, done, tool calls, approvals, errors and voice.
> L16: Chat interfaces for AI assistants have moments that classic UI sound sets don't cover:
> L155: Every sound is synthesized in code: no samples, no recordings, no AI audio models.

## 星数曲线

```mermaid
xychart-beta
    title "Canni22/ai-chat-sounds 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-28 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f19f6bc3d082` · [字段定义](../../DATASET.md)*
