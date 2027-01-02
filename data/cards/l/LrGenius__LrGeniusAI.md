# LrGenius/LrGeniusAI

⭐ 74 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/LrGenius/LrGeniusAI) · [官网](https://lrgenius.com) · 个人维护

**Lightroom Classic 插件：AI 打标、描述、语义搜索与编辑**

面向 Lightroom Classic 用户的插件，为照片自动生成标签与描述、支持自然语言语义搜索、AI 辅助 develop 编辑（beta）、照片分拣、人脸聚类与基于 BioCLIP 2 的端侧物种识别。内置本地后端服务器（Rust），macOS 走 MLX、Windows 走 llama.cpp，也支持 Ollama、LM Studio 及 OpenAI 兼容云端接口。安装方式为下载 release ZIP 并经 Plug-in Manager 加载；README 提示首次运行前备份目录，且安装包未做代码签名。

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

- 本地视觉模型打标/描述，macOS 用 MLX、Windows 用 llama.cpp（Vulkan）
- 自然语言语义搜索并自动生成相关性排序的 Collection
- BioCLIP 2 端侧物种识别，无 LLM 幻觉学名
- MCP 接口让 Claude Code 等助手操作图库目录

## 适用场景

- 给大量照片自动生成关键词与描述元数据
- 用自然语言在图库中找回特定场景的照片
- 在本地离线环境做隐私优先的照片分析

## 场景标签

`语义搜索` `目标检测` · 领域:知识与检索

## 证据(README 行号)

> L13: **LrGeniusAI** brings the power of modern Large Language Models (LLMs) directly into Adobe Lightroom Classic. It an
> L24: - **🦋 Species Identification (on-device):** Identify animals, plants and fungi down to the species with **BioCLIP 2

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3819e151196e` · [字段定义](../../DATASET.md)*
