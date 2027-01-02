# Fangyuan025/Chaty

⭐ 64 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Fangyuan025/Chaty) · [官网](https://chaty.ca) · 个人维护 · 中文 README

**本地开源模型桌面应用：聊天、编程Agent、图像音乐生成全在一个窗口**

一款运行在 macOS/Windows/Linux 的桌面应用，把磁盘上的开源模型组织进六个功能：聊天、编码 Agent、图像工作室、音乐工作室、本地文档问答与语音对话。模型经 llama.cpp（GGUF，Metal/Vulkan）或 Apple Silicon 上的 MLX 运行，图像走 stable-diffusion.cpp，音乐走 audio.cpp，内置模型商店可搜索 Hugging Face。编码 Agent 针对小模型的工具调用格式、编辑校验与缓存复用做了适配。无账号、无云、无遥测，MIT 许可，提供 Release 安装包。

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

- 六个功能共用同一批本地模型：聊天、编码 Agent、图像、音乐、文档问答、语音
- GGUF 走 llama.cpp（Metal/Vulkan），Apple Silicon 上原生支持 MLX
- 编码 Agent 按各模型训练时的格式处理工具调用，编辑边写边校验
- MCP 服务器、Markdown 技能与浏览器驱动等可扩展工具

## 适用场景

- 在笔记本上离线运行开源模型聊天和写代码
- 本地生成图片和音乐并管理自己的模型文件
- 用本地模型索引和检索自己的 PDF/文档并引用出处
- 免开服务器、无 API key 地搭建语音对话

## 场景标签

`编码 Agent` `图像生成` `文档问答` `语音 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Chat, a coding agent, image and music studios, answers from your own documents, and a voice to talk to —
> L19:  macOS (Apple Silicon) · Windows 10/11 · Linux (AppImage) — GGUF on llama.cpp, MLX natively on Apple Silicon, text-
> L29: - **GGUF and MLX, both native.** llama.cpp on Metal or Vulkan on every platform, MLX on Apple Silicon, and a model 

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `625429634ca9` · [字段定义](../../DATASET.md)*
