# SyntheticAutonomicMind/SAM

⭐ 133 · Swift · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/SyntheticAutonomicMind/SAM) · 个人维护

**给非开发者的本地优先 macOS AI 助手：文档问答/研究/图像/语音**

原生 macOS 桌面应用，面向非技术用户，提供文档问答（PDF/Word/Excel）、联网购物与旅游研究、经 ALICE 的文生图、语音唤醒与语音识别、个性化人格、本地历史语义搜索与文件管理。模型接入采取本地与云端双路径：MLX 或 llama.cpp 本地推理保证数据不出机，也可切换 OpenAI/Gemini/DeepSeek 等云服务商，会话中可随时切换。Homebrew 安装，需 macOS 14+。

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

- 本地 MLX / llama.cpp 推理，数据保留在 Mac 上，零遥测
- 同一会话中切换云/本地多个 OpenAI 兼容服务商
- "Hey SAM" 语音唤醒与离线语音识别/合成
- 文档问答、LoRA 适配器与自定义模型训练

## 适用场景

- 上传 PDF 或表格文件后用自然语言提问
- 在一个对话里跨 Amazon/Walmart/eBay 做购物调研
- 在离线环境下用语音与本地模型完成写作辅助

## 场景标签

`AI 助手` `文档问答` `图像生成` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: **A native macOS AI assistant that remembers, gets work done, and keeps your data on your Mac.**
> L15: SAM is a native macOS app for people who aren't developers. Say "Hey SAM" to go hands-free. Upload a PDF and ask qu
> L17: **Your data stays on your Mac.** Run local models with MLX or llama.cpp and nothing leaves your machine. Switch to 

## 星数曲线

```mermaid
xychart-beta
    title "SyntheticAutonomicMind/SAM 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-11", "2026-11-19", "2026-11-26", "2026-12-06"]
    y-axis "stars" 131 --> 135
    line [132, 133, 134, 133, 133]
```

2026-11-06 132 → 2026-12-06 133（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c60fe3efaf27` · [字段定义](../../DATASET.md)*
