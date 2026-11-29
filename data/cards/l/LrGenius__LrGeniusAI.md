# LrGenius/LrGeniusAI

⭐ 65 · Rust · AGPL-3.0 · 推送 2026-11-26 · [GitHub](https://github.com/LrGenius/LrGeniusAI) · [官网](https://lrgenius.com) · 个人维护

**面向摄影师的 Lightroom Classic AI 插件：打标/修图/语义搜索**

以 Lua 插件加 Rust 本地服务器（geniusai-server）形式接入 Adobe Lightroom Classic，提供照片自动打标与描述、AI develop 编辑（beta）、自然语言语义搜索、图像筛选分组、人脸聚类命名、设备端物种识别（BioCLIP 2）与相似图查找。支持本地推理（macOS 用 MLX、Windows 用 llama.cpp，GGUF/Vulkan）与云端 API，并内置 MCP 桥接供 Claude Code 等助手操作目录。需经 Plug-in Manager 安装，修改目录前需备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地推理：macOS MLX / Windows llama.cpp，模型内置下载
- 云端与 OpenAI 兼容服务器（OpenRouter、LiteLLM、vLLM 等）均可接入
- 设备端 BioCLIP 2 物种识别，不依赖 LLM
- MCP 桥接与浏览器内聊天，让 AI 助手操作 Lightroom 目录

## 适用场景

- 批量给照片库生成关键词和描述元数据
- 用自然语言在图库里语义检索照片
- 让 AI 按个人风格生成 Lightroom develop 编辑
- 选片时自动分组连拍并挑出最佳帧

## 场景标签

`语义搜索` `图像视频处理` · 领域:知识与检索

## 证据(README 行号)

> L13: **LrGeniusAI** brings the power of modern Large Language Models (LLMs) directly into Adobe Lightroom Classic. It an
> L26: - **🏠 Built-In Local AI (no external app):** The backend runs vision models itself, using whichever engine suits th
> L79: - **Frontend / Lightroom Plugin:** Lua (Lightroom SDK)

## 星数曲线

```mermaid
xychart-beta
    title "LrGenius/LrGeniusAI 星数(近 13 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-29"]
    y-axis "stars" 52 --> 66
    line [53, 55, 56, 53, 58, 59, 60, 61, 62, 63, 64, 65, 65]
```

2026-10-27 53 → 2026-11-29 65（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3bae44647f49` · [字段定义](../../DATASET.md)*
