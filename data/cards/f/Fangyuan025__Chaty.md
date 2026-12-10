# Fangyuan025/Chaty

⭐ 60 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Fangyuan025/Chaty) · [官网](https://chaty.ca) · 个人维护 · 中文 README

**本地开源模型桌面应用：聊天、代码代理、图像音乐生成与文档问答**

面向 macOS（Apple Silicon）、Windows 与 Linux 的桌面应用，将本地运行的开源模型整合在一个窗口中：聊天界面（代码高亮、KaTeX、Mermaid、Canvas、网页搜索、历史导出）、针对小模型设计的编码代理（按模型训练格式解析工具调用、边写边校验编辑、五级权限模式、MCP 扩展、SWE-bench 子集自评 15/45）、文生图（stable-diffusion.cpp 与 MLX）、文生音乐（audio.cpp）、本地文档索引与引用式问答、以及 Whisper 语音的实时对话。模型从 Hugging Face 内置商店搜索下载，数据全部留在本地文件夹。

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

- GGUF（llama.cpp，Metal/Vulkan）与 Apple Silicon 原生 MLX 双引擎
- 针对小模型的编码代理：按模型方言解析工具调用、编辑实时校验、失败即验证门控
- 文生图（stable-diffusion.cpp/MLX）与文生音乐（audio.cpp）工作室
- 本地文档索引、引用式回答、双主播播客生成与 Whisper 语音对话

## 适用场景

- 在没有网络和云服务的情况下本地使用开源模型聊天与写代码
- 在笔记本上运行文生图和文生音乐模型
- 让模型问答自己磁盘上的 PDF、Word、幻灯片等文档
- 通过语音与本地模型免手操作对话

## 场景标签

`编码 Agent` `图像生成` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L9: Chat, a coding agent, image and music studios, answers from your own documents, and a voice to talk to —
> L27: - **One app, six jobs.** Chat, a coding agent, an image studio, a music studio, answers from your own documents, an
> L29: - **GGUF and MLX, both native.** llama.cpp on Metal or Vulkan on every platform, MLX on Apple Silicon, and a model 

## 星数曲线

```mermaid
xychart-beta
    title "Fangyuan025/Chaty 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-28", "2026-11-30", "2026-12-10"]
    y-axis "stars" 56 --> 61
    line [57, 58, 59, 60, 60]
```

2026-11-11 57 → 2026-12-10 60（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `e6ab8aee452d` · [字段定义](../../DATASET.md)*
