# Fangyuan025/Chaty

⭐ 63 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Fangyuan025/Chaty) · [官网](https://chaty.ca) · 个人维护 · 中文 README

**本地开源模型桌面应用：聊天、编程 agent、图像/音乐/语音一体化**

一款在本地运行开源模型的桌面应用（macOS/Windows/Linux），集成六个功能：聊天、面向小模型的 coding agent、图像生成工作室、音乐生成工作室、本地文档问答与语音对话。模型格式支持 GGUF（llama.cpp，Metal/Vulkan）与 Apple Silicon 上的 MLX，应用内置 Hugging Face 模型商店。无账号、无云端、无遥测，数据全部保存在本地文件夹。编程 agent 支持工具调用格式适配、编辑校验、MCP 服务器扩展与五种权限模式。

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

- GGUF（llama.cpp）与 MLX 双引擎原生支持，内置 Hugging Face 模型搜索与下载
- 面向小模型的 coding agent：按模型训练格式适配工具调用、编辑实时校验、支持 MCP 服务器
- 本地文档索引与检索问答，支持 PDF/Word/幻灯片等格式并标注引用出处
- 文本生成图像（stable-diffusion.cpp）与文本生成音乐（audio.cpp）工作室

## 适用场景

- 在笔记本上离线运行本地模型完成聊天与文档问答
- 用本地小模型驱动 coding agent 修改项目代码
- 本地生成图像和音乐，无云端依赖
- 通过语音与本地模型免提交互对话

## 场景标签

`聊天机器人` `编码 Agent` `图像生成` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L10: on open models running entirely on your own Mac or PC. No account, no cloud, no telemetry.
> L27: - **One app, six jobs.** Chat, a coding agent, an image studio, a music studio, answers from your own documents, an
> L29: - **GGUF and MLX, both native.** llama.cpp on Metal or Vulkan on every platform, MLX on Apple Silicon, and a model 

## 星数曲线

```mermaid
xychart-beta
    title "Fangyuan025/Chaty 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-11-30", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 57 --> 64
    line [58, 59, 60, 61, 62, 63, 63]
```

2026-11-24 58 → 2026-12-23 63（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `d81a61cdbf94` · [字段定义](../../DATASET.md)*
