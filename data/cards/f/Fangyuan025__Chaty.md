# Fangyuan025/Chaty

⭐ 63 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Fangyuan025/Chaty) · [官网](https://chaty.ca) · 个人维护 · 中文 README

**本地运行开源模型的桌面应用：聊天、编码代理、图像与音乐生成**

Chaty 是一个本地桌面应用，把磁盘上的开源模型组织成六个功能：聊天、编码代理、图像工作室、音乐工作室、基于自有文档的问答和语音对话。后端调用 llama.cpp（GGUF）与 Apple Silicon 上的 MLX，图像走 stable-diffusion.cpp，音乐走 audio.cpp，均在辅助进程中运行。内置模型商店可搜索 Hugging Face 并按内存提示可用文件。编码代理针对小模型的工具调用格式、编辑校验与错误拦截做了处理，提供五种权限模式与 MCP 扩展。覆盖 macOS、Windows、Linux，无账号、无云端、无遥测。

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

- 六合一本地模型桌面应用：聊天、编码代理、图像、音乐、文档问答、语音
- GGUF（llama.cpp，Metal/Vulkan）与 MLX 双引擎原生支持
- 编码代理按各模型训练格式处理工具调用，编辑写入时校验，五种权限模式
- 支持 MCP 服务器与 Markdown 技能扩展，可经 Agent Client Protocol 接入其他应用

## 适用场景

- 在笔记本上离线运行本地模型进行对话和写作
- 用小模型在本地项目里执行代码修改与测试
- 对本地 PDF/Word/幻灯片文档做检索问答与引用溯源
- 本地生成图片和音乐并保留完整生成参数

## 场景标签

`聊天机器人` `编码 Agent` `图像生成` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L9: Chat, a coding agent, image and music studios, answers from your own documents, and a voice to talk to —
> L27: - **One app, six jobs.** Chat, a coding agent, an image studio, a music studio, answers from your own documents, an
> L50: A coding agent for the model you can actually run. Switch to **Code**, open a folder, describe the task. The agent 

## 星数曲线

```mermaid
xychart-beta
    title "Fangyuan025/Chaty 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-26"]
    y-axis "stars" 57 --> 64
    line [58, 59, 60, 61, 62, 63, 63]
```

2026-11-27 58 → 2026-12-26 63（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `564f5964e1c5` · [字段定义](../../DATASET.md)*
