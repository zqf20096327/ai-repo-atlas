# yw0nam/YUI

⭐ 40 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/yw0nam/YUI) · [官网](https://yw0nam.github.io/YUI/) · 个人维护

**把已有 AI agent 变成桌面 VRM 形象伴侣的应用**

YUI 是一个桌面伴侣应用：以透明置顶窗口形式呈现 VRM 角色，支持行走、攀爬窗口边缘、坐下等桌面动作，将用户输入转交已运行的 agent（OpenClaw、Hermes Agent 或任意 OpenAI 兼容端点）并展示其回答，本身不携带模型。支持语音输入/输出、图片发送、最多 4 个角色并存、自定义 VRM 模型与角色卡、插件工具、提醒与专注陪伴功能。提供 macOS（Apple Silicon）与 Windows x64 安装包，Linux 与 Intel Mac 不受官方支持。许可证为 PolyForm Noncommercial，商用需作者许可。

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

- 支持 OpenClaw、Hermes Agent 及任意 OpenAI 兼容端点作为后端
- 语音对话（TTS 可选 Irodori/OpenAI/Fish Audio/Qwen3-TTS/Style-Bert-VITS2，STT 走 OpenAI 兼容转写服务器）
- 最多同时运行 4 个角色，支持自定义 VRM 模型、.vrma 动作与角色卡导入导出
- 插件机制提供浏览器等工具，可读取 Claude Code 与 Codex 的会话记录

## 适用场景

- 给已在运行的编码 agent 一个带语音的桌面形象
- 用快捷键在任何应用里唤起对话、发图或语音提问
- 让角色在屏幕上陪伴、提醒日程和晨间简报

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L30: 2. Pick the agent you already run, **OpenClaw** or **Hermes Agent**, and choose **Copy prompt**. Give the prompt to
> L77: - **YUI is the body.** It notices what happens on your desktop, passes it to the brain, and gives the answer a face
> L79: - **A plain model server works too.** Any OpenAI-compatible endpoint gives you chat, and expressions when the model

## 星数曲线

```mermaid
xychart-beta
    title "yw0nam/YUI 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 25 --> 41
    line [26, 27, 28, 29, 30, 37, 39, 40, 40]
```

2026-12-04 26 → 2027-01-02 40（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b3de3c4cb533` · [字段定义](../../DATASET.md)*
