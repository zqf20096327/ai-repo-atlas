# Fangyuan025/Chaty

⭐ 64 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Fangyuan025/Chaty) · [官网](https://chaty.ca) · 个人维护 · 中文 README

**本地开源模型的私有桌面应用：聊天、编码代理、图像/音乐生成**

一个运行在用户自己电脑上的桌面应用，整合六类功能：聊天、面向小模型设计的编码代理、文生图与文生音乐工作室、基于本地文档的问答检索，以及语音对话。模型推理在本地完成：GGUF 走 llama.cpp（Metal/Vulkan），Apple Silicon 上原生支持 MLX，图像用 stable-diffusion.cpp，音乐用 audio.cpp。应用内搜索并下载 Hugging Face 模型，无需账号、云服务或 API key，无遥测。提供 macOS（Apple Silicon）、Windows 10/11、Linux（AppImage）下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面向小模型的编码代理：按模型各自训练格式处理工具调用，边写边校验编辑
- GGUF（llama.cpp）与 MLX 双引擎，应用内搜索下载 Hugging Face 模型
- 本地文档索引与引用式问答，支持 Deep Research 报告与双人播客生成
- Live 语音模式：Whisper 语音识别、本地语音朗读，CPU 运行语音

## 适用场景

- 在笔记本上离线使用本地开源模型聊天和写代码
- 本地生成图片和音乐并保留完整生成参数
- 对本地 PDF/Word/幻灯片等文档做引用式问答
- 无需云端、无账号的私有 AI 工作环境

## 场景标签

`编码 Agent` `图像生成` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L9: Chat, a coding agent, image and music studios, answers from your own documents, and a voice to talk to —
> L27: - **One app, six jobs.** Chat, a coding agent, an image studio, a music studio, answers from your own documents, an
> L50: A coding agent for the model you can actually run. Switch to **Code**, open a folder, describe the task. The agent 

## 星数曲线

```mermaid
xychart-beta
    title "Fangyuan025/Chaty 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-30", "2027-01-02"]
    y-axis "stars" 59 --> 65
    line [60, 61, 62, 63, 64, 64]
```

2026-12-04 60 → 2027-01-02 64（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `c3c9f5e16c41` · [字段定义](../../DATASET.md)*
