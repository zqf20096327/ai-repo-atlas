# Xyroset/ai-digital-doppelganger

⭐ 10 · Jupyter Notebook · MIT · 推送 2026-09-15 · [GitHub](https://github.com/Xyroset/ai-digital-doppelganger) · 个人维护

**在 Google Colab 免费搭建多模态 Telegram AI 伴侣机器人**

以 Colab notebook 形式分发的 Telegram 机器人项目：本地 LLM（经 Unsloth 在 T4 GPU 运行）负责对话人格，Coqui XTTS 实现零样本语音克隆与语音回复，Groq API 负责图像识别与语音转录，Aiogram 驱动 Telegram 交互。支持文本/语音/图片输入，保留会话上下文并可命令清除。用户需自备 Telegram bot token 与 Groq API key，模型文件夹放 Google Drive，人格质量取决于数据量与音频质量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 LLM 运行于 Colab T4 GPU，无需付费 OpenAI API
- Coqui XTTS 零样本语音克隆（10-15 秒参考音频）
- Groq API 实现图像识别与语音转录
- 可用自己的 Telegram/Discord 聊天记录微调人格

## 适用场景

- 在 Telegram 上创建自己或朋友的数字化身
- 搭建多模态个人 AI 助手（文字/语音/图片）
- 用聊天记录微调专属人格的陪伴机器人

## 场景标签

`聊天机器人` `语音合成` `微调` · 领域:对话与助手

## 证据(README 行号)

> L8: I put together this Colab notebook so you can spin up a fully multimodal AI companion for free using Google Colab's 
> L11: * 🧠 **Actually Smart:** Uses a local LLM running right in Colab. No need to pay for expensive OpenAI API keys.
> L31: * **Groq API:** Does the heavy lifting for lightning-fast image recognition (`meta-llama/llama-4-scout-17b-16e-inst

## 星数曲线

```mermaid
xychart-beta
    title "Xyroset/ai-digital-doppelganger 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-15"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-15 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `9315224fbeac` · [字段定义](../../DATASET.md)*
