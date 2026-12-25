# yohasebe/openai-chat-api-workflow

⭐ 320 · Ruby · MIT · 推送 2026-11-28 · [GitHub](https://github.com/yohasebe/openai-chat-api-workflow) · [官网](https://github.com/yohasebe/openai-text-completion-workflow) · 个人维护

**Alfred 5 工作流：在 Mac 上调用 OpenAI 模型对话、生图与语音**

面向 Alfred 5（Powerpack）用户的 macOS 工作流，通过 OpenAI Chat API 提供从任意应用发起提问、本地浏览器 web UI 续聊、文件/截图问答（PDF/Office/图片/代码）、图像生成与编辑、语音输入转录（Whisper）与文本朗读（TTS）。API key 可存于 1Password CLI 或 macOS keychain。要求 Alfred 5 Powerpack 与 OpenAI API key；Terminal 录音需可选 SoX，1Password CLI 为可选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Alfred 任意应用内选中文本发问，答案流入本地 web UI 可续聊、导入导出对话
- 支持文件与屏幕截图问答，覆盖图片、PDF/Word/Excel/PowerPoint 及多种代码文件
- 图像生成、迭代润色与自有图片编辑；语音输入、音频文件转录与文本转语音
- API key 可经 1Password CLI 引用或存入 macOS keychain，密钥不落工作流文件夹

## 适用场景

- 在 macOS 任意应用中选中文字直接向 GPT 提问或翻译
- 上传文档或截屏后基于内容提问
- 用自然语言迭代生成并润色图片
- 语音口述提示词或将音频文件转写为文本

## 场景标签

`聊天机器人` `图像生成` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: 🎩 An Alfred 5 workflow that brings OpenAI's models to your Mac: ask questions from Alfred or from any app, continue 
> L24: - Alfred 5 with the Powerpack

## 星数曲线

```mermaid
xychart-beta
    title "yohasebe/openai-chat-api-workflow 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-14", "2026-12-24", "2026-12-25"]
    y-axis "stars" 317 --> 321
    line [318, 319, 320, 320]
```

2026-11-26 318 → 2026-12-25 320（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ca3dd089235b` · [字段定义](../../DATASET.md)*
