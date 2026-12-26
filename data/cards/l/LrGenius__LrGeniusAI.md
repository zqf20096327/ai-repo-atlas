# LrGenius/LrGeniusAI

⭐ 72 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/LrGenius/LrGeniusAI) · [官网](https://lrgenius.com) · 个人维护

**把 LLM 带入 Lightroom Classic 的照片标注/检索/修图插件**

面向 Adobe Lightroom Classic 的插件，由 Lua 插件与 Rust 后端（geniusai-server）组成。功能包括：LLM 自动生成标签与描述、AI 修图配方（beta）、语义自由文本搜索（SigLIP2 嵌入）、相似图查找、选片分组、人脸检测聚类（YuNet+FaceNet）、基于 BioCLIP 2 的端侧物种识别。本地推理支持 macOS 的 MLX 与 Windows 的 llama.cpp（GGUF/Vulkan），亦可接云端 API。提供 MCP 接口供 Claude Code、Cursor 等 AI 助手操作目录。安装方式为下载 Release ZIP 后经 Plug-in Manager 挂载；AGPL-3.0 许可，首次运行前需备份目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地推理引擎随平台内置：macOS 用 MLX，Windows 用 llama.cpp（GGUF/Vulkan），也支持 Ollama、LM Studio 与任意 OpenAI 兼容服务器
- BioCLIP 2 端侧物种识别，不确定时停在确定的分类阶元
- MCP 接口让 Claude Code、Cursor 等助手检索并操作 Lightroom 目录
- Style Training：从用户自己的修图记录学习编辑风格

## 适用场景

- 为照片库批量生成标签、描述与关键词
- 用自然语言在图库中做语义搜索
- 离线环境下私密地完成图像分析与物种识别
- 通过 MCP 让 AI 助手代为选片、评分与编辑

## 场景标签

`语义搜索` `人脸识别` `目标检测` · 领域:知识与检索

## 证据(README 行号)

> L13: **LrGeniusAI** brings the power of modern Large Language Models (LLMs) directly into Adobe Lightroom Classic. It an
> L26: - **🏠 Built-In Local AI (no external app):** The backend runs vision models itself, using whichever engine suits th
> L27: - **☁️ Local & Cloud Models:** Also supports local AI models via **Ollama** and **LM Studio** (found automatically)

## 星数曲线

```mermaid
xychart-beta
    title "LrGenius/LrGeniusAI 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-26"]
    y-axis "stars" 64 --> 73
    line [65, 66, 67, 68, 69, 72, 72]
```

2026-11-27 65 → 2026-12-26 72（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8bb82b62aff8` · [字段定义](../../DATASET.md)*
