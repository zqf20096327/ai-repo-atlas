# yw0nam/YUI

⭐ 40 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/yw0nam/YUI) · [官网](https://yw0nam.github.io/YUI/) · 个人维护

**把已有 AI agent 变成桌面 VRM 桌宠的客户端**

一款 macOS/Windows 桌面应用：将用户已在运行的 agent（OpenClaw、Hermes Agent）或任意 OpenAI 兼容模型端点接入为一个 VRM 虚拟形象，以透明置顶覆盖层形式显示在屏幕上，具备走动、攀爬窗口、跟随鼠标等桌面动画。本体不做推理，仅转发桌面事件并展示回答（文本气泡与 TTS 语音）。支持最多四个角色、自选 VRM 模型与动作、STT/TTS 后端选择、插件工具（浏览器、终端共享）以及阅读 Claude Code/Codex 会话。提供 .dmg/.exe/.msi 安装包，Intel Mac 与 Linux 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持接入 OpenClaw、Hermes Agent 或任意 OpenAI 兼容端点
- VRM 桌宠覆盖层：走动、攀爬窗口、视线跟随鼠标
- 可选 TTS（Irodori/OpenAI/Fish Audio/Qwen3-TTS/Style-Bert-VITS2）与语音输入
- 插件系统提供浏览器、终端共享及 Claude Code/Codex 会话面板

## 适用场景

- 给已有的编程或对话 agent 配一个桌面虚拟形象
- 通过语音或快捷键与 agent 随时交互
- 让桌宠在屏幕上提示会议提醒与晨间简报

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L77: - **YUI is the body.** It notices what happens on your desktop, passes it to the brain, and gives the answer a face
> L78: - **Your agent is the brain.** OpenClaw and Hermes Agent bring memory, a persona, background work and turns they st

## 星数曲线

```mermaid
xychart-beta
    title "yw0nam/YUI 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 25 --> 41
    line [26, 27, 28, 29, 30, 37, 39, 40]
```

2026-12-03 26 → 2027-01-01 40（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8f2f98053e34` · [字段定义](../../DATASET.md)*
