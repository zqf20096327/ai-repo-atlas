# clarkhjc/qllama

⭐ 19 · C++ · MIT · 推送 2026-12-12 · [GitHub](https://github.com/clarkhjc/qllama) · 个人维护 · 中文 README

**macOS 本地 LLM 聊天客户端，离线对话与模型下载**

基于 Qt 6 Widgets 构建的 macOS/Apple Silicon 本地聊天客户端，直接调用 llama.cpp 0.9.0 C API，完全离线运行。提供流式 Markdown 输出、KV 缓存复用与上下文压缩、加载 mmproj 投影器后的图像问答（最多 4 张）、多会话管理与导出、Hugging Face GGUF 模型搜索下载（含镜像回退）。需自行编译 llama.cpp 与 Qt 6 环境，通过 pack.sh 打包 DMG。仅支持 macOS（Metal 依赖）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式 Markdown 聊天与 KV 缓存复用、上下文压缩
- 加载 mmproj 投影器后支持最多 4 张图像的多模态问答
- Hugging Face GGUF 模型管理器，自动回退镜像下载
- 多会话管理，导出 Markdown/JSON，中英界面切换

## 适用场景

- 在 Apple Silicon Mac 上离线运行本地大模型对话
- 下载并管理 GGUF 模型文件
- 对本地图片进行模型问答
- 管理多个聊天会话并导出记录

## 场景标签

`聊天机器人` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L1: # qllama · Qt + llama.cpp Local LLM Chat Client
> L3: A local LLM chat client built with **Qt 6 Widgets** (macOS / Apple Silicon) that talks directly
> L4: to the **llama.cpp 0.9.0** C API. Metal accelerated, streaming and fully offline.

## 星数曲线

```mermaid
xychart-beta
    title "clarkhjc/qllama 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21"]
    y-axis "stars" 5 --> 20
    line [6, 7, 8, 10, 12, 13, 15, 17, 18, 19, 19]
```

2026-12-05 6 → 2026-12-21 19（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `bc0aad103ae8` · [字段定义](../../DATASET.md)*
