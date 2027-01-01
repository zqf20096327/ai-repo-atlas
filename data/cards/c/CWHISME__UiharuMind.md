# CWHISME/UiharuMind

⭐ 10 · C# · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/CWHISME/UiharuMind) · 个人维护 · 中文 README

**跨平台桌面 AI 助手：本地 GGUF 或 OpenAI 兼容接口，带智能体与快捷工具**

基于 Avalonia（.NET）构建的桌面应用：通过 llama.cpp 运行时本地运行 GGUF 模型，或接入任意 OpenAI 兼容接口（内置 provider 预设，API key 本地加密）。功能覆盖 Chat/Agent 双模式（文件读写、shell、搜索等工具与三级权限）、群聊离席模式、角色扮演角色、RAG 知识库与记忆、全局快捷键工具（截屏 OCR、翻译、剪贴板历史、自动点击）、本地语音（audio.cpp）与生图（stable-diffusion.cpp）、token 用量统计。提供 macOS/Windows 安装包，Linux 仍在完善；发布包不含引擎二进制，运行时由应用按需下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 GGUF（llama.cpp）与 OpenAI 兼容远程接口双路径，API key 本地加密
- Agent 模式带工作区文件夹、三级权限与子代理/定时任务面板
- 群聊离席模式：多代理按顺序/并行轮次持续工作，产出汇总到 artifact 板
- 内置语音合成/识别（audio.cpp）与图像生成（stable-diffusion.cpp），本地运行

## 适用场景

- 在本地运行 GGUF 模型进行私密对话与文档问答
- 让智能体在工作文件夹内执行文件操作与搜索任务
- 多代理群聊按设定顺序持续讨论并汇总产出
- 用全局快捷键完成截屏 OCR、翻译、听写等日常操作

## 场景标签

`AI 助手` `文档问答` `图像生成` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L20: UiharuMind is a cross-platform desktop AI assistant. It runs GGUF models locally through llama.cpp, or talks to
> L22: while you are away, and a set of quick tools — screenshot OCR, translation, clipboard history, auto click — that st
> L32: - **Chat and Agent modes** — one conversation page, switched in the left sidebar. *Chat* is a plain conversation;

## 星数曲线

```mermaid
xychart-beta
    title "CWHISME/UiharuMind 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4eeae428a64c` · [字段定义](../../DATASET.md)*
