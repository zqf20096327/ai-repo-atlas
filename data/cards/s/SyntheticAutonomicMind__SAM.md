# SyntheticAutonomicMind/SAM

⭐ 133 · Swift · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/SyntheticAutonomicMind/SAM) · 个人维护

**面向非开发者的 macOS 本地 AI 助手：文档问答、语音控制与任务执行**

原生 macOS 应用，为非开发者设计，支持语音唤醒（"Hey SAM"）、PDF/Word/Excel 文档问答、在线比价研究、邮件与报告撰写、计算与单位换算、文件语音管理等。核心机制：本地模型（MLX/llama.cpp）保证数据不出机，亦可切换 OpenAI、Gemini、DeepSeek 等云服务商，支持对话中途切换 provider；对话本地存储、API 密钥存于 Keychain、无遥测。通过 Homebrew 安装，需 macOS 14+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行 MLX/llama.cpp 模型，数据留在 Mac 上
- 多 AI provider 接入并支持对话中途切换
- "Hey SAM" 语音唤醒与语音识别/合成，可离线工作
- 通过 ALICE 生成图像，支持 CivitAI/HuggingFace 模型与 LoRA 适配器

## 适用场景

- 不上传文档到云端的前提下在本地问答 PDF 与 Office 文档
- 在一次对话里跨 Amazon/Walmart/eBay 研究想买的商品
- 语音免手操作文件与任务管理
- 用自己的文档微调训练专属模型

## 场景标签

`AI 助手` `文档问答` `图像生成` `微调` · 领域:对话与助手

## 证据(README 行号)

> L3: **A native macOS AI assistant that remembers, gets work done, and keeps your data on your Mac.**
> L15: SAM is a native macOS app for people who aren't developers. Say "Hey SAM" to go hands-free. Upload a PDF and ask qu
> L70:  Choose from local models (MLX, llama.cpp) or cloud providers (OpenAI, GitHub Copilot, Google Gemini, DeepSeek, Min

## 星数曲线

```mermaid
xychart-beta
    title "SyntheticAutonomicMind/SAM 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-19"]
    y-axis "stars" 132 --> 135
    line [134, 133, 133]
```

2026-11-20 134 → 2026-12-19 133（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2adb99dc69c1` · [字段定义](../../DATASET.md)*
