# Fangyuan025/Chaty

⭐ 60 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Fangyuan025/Chaty) · [官网](https://chaty.ca) · 个人维护 · 中文 README

**本地开源模型桌面应用：聊天/编程代理/图像/音乐/文档问答**

面向个人用户的本地桌面应用，将磁盘上的开源模型投入使用：聊天、面向小模型设计的编码代理、文生图与文生音乐工作室、基于自有文档的问答（本地索引、引用出处）以及语音对话。引擎层面 GGUF 走 llama.cpp（Metal/Vulkan），Apple Silicon 上原生支持 MLX，图像走 stable-diffusion.cpp，音乐走 audio.cpp，各在独立 helper 进程运行。提供 macOS（Apple Silicon）、Windows、Linux（AppImage）安装包，无账号、无遥测，数据与模型存于本地文件夹。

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

- 一个应用六类功能：聊天、编码代理、图像、音乐、文档问答、语音
- 编码代理针对小模型：按模型训练格式解析工具调用、编辑即写即校验、回合结束前验证
- GGUF（llama.cpp Metal/Vulkan）与 MLX 双引擎，应用内搜索 Hugging Face 下载模型
- 五级权限模式与工作区文件访问限制，macOS 上 shell 运行于系统沙箱

## 适用场景

- 在笔记本上本地运行开源模型进行聊天和文档问答
- 让小模型编码代理读取、编辑并运行本地项目代码
- 本地文生图、文生音乐生成并保留完整生成参数
- 离线语音对话，英文或中文读出回答

## 场景标签

`聊天机器人` `编码 Agent` `图像生成` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L10: on open models running entirely on your own Mac or PC. No account, no cloud, no telemetry.
> L19:  macOS (Apple Silicon) · Windows 10/11 · Linux (AppImage) — GGUF on llama.cpp, MLX natively on Apple Silicon, text-
> L49: A coding agent for the model you can actually run. Switch to **Code**, open a folder, describe the task. The agent 

## 星数曲线

```mermaid
xychart-beta
    title "Fangyuan025/Chaty 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 53 --> 61
    line [55, 57, 54, 57, 58, 59, 60, 60]
```

2026-10-29 55 → 2026-12-01 60（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `3b8d3218b2be` · [字段定义](../../DATASET.md)*
