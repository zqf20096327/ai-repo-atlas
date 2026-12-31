# Fangyuan025/Chaty

⭐ 64 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Fangyuan025/Chaty) · [官网](https://chaty.ca) · 个人维护 · 中文 README

**本地运行开源模型的桌面应用：聊天、编码、图像、音乐、文档问答**

Chaty 是一个隐私优先的桌面应用，把磁盘上的开源模型投入实际使用，集成六类功能：聊天、面向小模型设计的编码 agent、文生图、文生音乐、基于本地文档的问答与语音对话。模型完全本地运行，无需账户、云服务或 API key；后端在 llama.cpp（Metal/Vulkan）上跑 GGUF，Apple Silicon 上原生支持 MLX，图像走 stable-diffusion.cpp，音乐走 audio.cpp，均在独立 helper 进程中运行。针对小模型的工具调用格式、编辑校验与缓存复用做了专门处理。提供 macOS、Windows、Linux 下载。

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

- 一个应用集成聊天、编码 agent、图像与音乐工作室、文档问答、语音
- GGUF 走 llama.cpp（Metal/Vulkan），Apple Silicon 原生 MLX
- 编码 agent 按模型训练格式处理工具调用，编辑边写边校验，五档权限模式
- MCP 服务器扩展、Markdown 技能、应用内 Hugging Face 模型搜索与下载

## 适用场景

- 在笔记本上离线跑本地模型聊天和写代码
- 用本地模型生成图片和音乐
- 对本地 PDF/Word/幻灯片做检索问答并引用出处
- 免提语音对话（英语或中文）

## 场景标签

`聊天机器人` `编码 Agent` `图像生成` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L9: Chat, a coding agent, image and music studios, answers from your own documents, and a voice to talk to —
> L10: on open models running entirely on your own Mac or PC. No account, no cloud, no telemetry.
> L27: - **One app, six jobs.** Chat, a coding agent, an image studio, a music studio, answers from your own documents, an

## 星数曲线

```mermaid
xychart-beta
    title "Fangyuan025/Chaty 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-30", "2026-12-31"]
    y-axis "stars" 59 --> 65
    line [60, 61, 62, 63, 64, 64]
```

2026-12-02 60 → 2026-12-31 64（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `0891ccf26b85` · [字段定义](../../DATASET.md)*
