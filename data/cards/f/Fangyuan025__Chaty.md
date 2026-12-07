# Fangyuan025/Chaty

⭐ 60 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Fangyuan025/Chaty) · [官网](https://chaty.ca) · 个人维护 · 中文 README

**本地开源模型桌面应用：聊天、编码代理、图像/音乐生成、文档问答与语音**

面向 macOS（Apple Silicon）、Windows、Linux 的桌面应用，把运行在本机的开源模型组织进一个窗口：聊天界面（推理流式渲染、KaTeX/Mermaid、画布、免密钥网页搜索）、针对小模型设计的编码代理（按模型训练格式解析工具调用、编辑写入时校验、五档权限模式、MCP 服务器扩展）、文生图与文生音乐工作室（stable-diffusion.cpp 与 audio.cpp 独立辅助进程）、本地文档索引与引用式问答、Whisper 语音对话。模型支持 GGUF（llama.cpp，Metal/Vulkan）与 Apple Silicon 上的 MLX，应用内搜索并下载 Hugging Face 模型。无账号、无云端、无遥测，数据存于本地文件夹。提供安装包下载。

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

- 一个应用集成聊天、编码代理、图像、音乐、文档问答与语音六种功能
- 针对小模型的编码代理：按各模型聊天模板读取工具调用、编辑实时校验、五档权限模式
- GGUF 走 llama.cpp（Metal/Vulkan），Apple Silicon 原生跑 MLX，文生图/音乐走独立辅助进程
- 本地文档索引引用式问答，Whisper 语音在 CPU 运行；无账号无遥测

## 适用场景

- 在不联网、不注册账号的前提下本地运行开源模型对话
- 用本地小模型在项目里执行读代码、改代码、跑测试的编码任务
- 本地生成图像与音乐并保留生成参数
- 对本地 PDF/Word/表格文档做检索问答与深度研究报告

## 场景标签

`聊天机器人` `编码 Agent` `图像生成` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L9: Chat, a coding agent, image and music studios, answers from your own documents, and a voice to talk to —
> L27: - **One app, six jobs.** Chat, a coding agent, an image studio, a music studio, answers from your own documents, an
> L49: A coding agent for the model you can actually run. Switch to **Code**, open a folder, describe the task. The agent 

## 星数曲线

```mermaid
xychart-beta
    title "Fangyuan025/Chaty 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-28", "2026-11-30", "2026-12-07"]
    y-axis "stars" 53 --> 61
    line [54, 57, 58, 59, 60, 60]
```

2026-11-07 54 → 2026-12-07 60（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `edef878f049a` · [字段定义](../../DATASET.md)*
