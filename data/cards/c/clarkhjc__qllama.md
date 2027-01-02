# clarkhjc/qllama

⭐ 24 · C++ · MIT · 推送 2026-12-12 · [GitHub](https://github.com/clarkhjc/qllama) · 个人维护 · 中文 README

**macOS 本地 LLM 聊天客户端，Qt6+llama.cpp 离线运行**

基于 Qt 6 Widgets 的 macOS（Apple Silicon）本地大模型聊天客户端，通过 llama.cpp 0.9.0 C API 对接 GGUF 模型，全程离线运行并提供 Metal 加速。功能覆盖流式 Markdown 输出、KV 前缀复用与消息级编辑/重生成、加载 mmproj 后的多模态图片问答、多会话管理与导出、Hugging Face GGUF 模型搜索下载（含镜像回退）。需自行用 CMake/Ninja 从源码构建，pack.sh 可打包 DMG 并由 GitHub Actions 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式 Markdown 聊天与代码高亮，KV 复用与消息级分支重生成
- 加载 mmproj 投影器后支持多图问答（长边缩至 1280px 控制视觉 token）
- Hugging Face GGUF 模型搜索与下载，自动回退镜像
- 多会话管理，导出 Markdown/JSON，中英界面切换

## 适用场景

- 在 Apple Silicon Mac 上完全离线运行本地大模型对话
- 对长对话做 KV 复用、消息分支与上下文压缩
- 从 Hugging Face 搜索并下载 GGUF 模型进行管理

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: A local LLM chat client built with **Qt 6 Widgets** (macOS / Apple Silicon) that talks directly
> L11: - Multimodal image Q&A after loading an mmproj projector (multiple images per message; images are downscaled to a 1
> L29: - macOS / Apple Silicon (Metal; macOS only for now)

## 星数曲线

```mermaid
xychart-beta
    title "clarkhjc/qllama 星数(近 12 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 25
    line [6, 7, 8, 10, 12, 13, 15, 17, 18, 19, 24, 24]
```

2026-12-05 6 → 2027-01-02 24（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4aabad8b7ea3` · [字段定义](../../DATASET.md)*
