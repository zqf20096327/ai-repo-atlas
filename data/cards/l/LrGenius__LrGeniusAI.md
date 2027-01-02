# LrGenius/LrGeniusAI

⭐ 74 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/LrGenius/LrGeniusAI) · [官网](https://lrgenius.com) · 个人维护

**Lightroom Classic 插件：AI 打标、描述、语义搜索与修片**

面向摄影工作者的 Lightroom Classic 插件（Lua 插件 + Rust 后端服务器），为图库照片自动生成标签、详细描述与 AI 修片参数，支持自然语言语义搜索、相似图查找、照片挑选分组与人脸聚类。本地推理路径内建 MLX（macOS）与 llama.cpp（Windows），也可接入 Ollama、LM Studio 及 OpenAI/Gemini/Claude 等云端 API；物种识别用 BioCLIP 2 在设备端运行。AGPL-3.0 许可，安装包未经代码签名，首次运行会修改 Lightroom 目录，README 提示先备份。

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

- 本地视觉模型推理内建：macOS 走 MLX，Windows 走 llama.cpp（GGUF/Vulkan）
- 云端与本地多后端：Ollama、LM Studio、OpenAI、Gemini、Claude、任意 OpenAI 兼容服务器
- BioCLIP 2 端侧物种识别（界门纲目科属种元数据）
- MCP agent 桥接：Claude Code/Cursor 等可搜索并操作图库目录

## 适用场景

- 批量给照片库自动打关键词与描述
- 用自然语言语义搜索图库中的照片
- 让 AI 按风格或自定义指令生成 Lightroom 修片参数
- 在设备端识别照片中的动植物物种

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L13: **LrGeniusAI** brings the power of modern Large Language Models (LLMs) directly into Adobe Lightroom Classic. It an
> L26: - **🏠 Built-In Local AI (no external app):** The backend runs vision models itself, using whichever engine suits th

## 星数曲线

```mermaid
xychart-beta
    title "LrGenius/LrGeniusAI 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 65 --> 75
    line [66, 67, 68, 69, 72, 73, 74, 74]
```

2026-12-04 66 → 2027-01-02 74（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `202e94f72f56` · [字段定义](../../DATASET.md)*
