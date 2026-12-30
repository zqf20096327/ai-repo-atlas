# yohasebe/openai-chat-api-workflow

⭐ 319 · Ruby · MIT · 推送 2026-12-29 · [GitHub](https://github.com/yohasebe/openai-chat-api-workflow) · [官网](https://yohasebe.github.io/openai-chat-api-workflow/) · 个人维护

**macOS Alfred 工作流：调用 OpenAI API 聊天/生图/语音**

面向 Alfred 5/6（需 Powerpack）用户的 OpenAI Chat API 工作流：在 Alfred 输入问题或发送选中文本，答案在本地运行的浏览器 Web UI 中继续对话；支持四种查询模式、文件与截图问答、图像生成/编辑/理解、语音输入、音频转录与文本朗读。需自备 OpenAI API key，可选存入 1Password 或 macOS 钥匙串；Web 搜索与图像等功能额外计费；终端录音需 SoX。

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

- Alfred 关键词/热键/Universal Action 三种触发方式，四种查询模式
- 本地 Web UI 支持多轮对话、模型与 reasoning effort 选择、聊天导出/导入
- 支持图像生成/编辑/理解、截图视觉提问（openai-vision）
- 语音输入、音频文件转录与文本朗读，API key 可存 1Password/钥匙串

## 适用场景

- 在 Alfred 里快速向 GPT 提问并把选中文本交给模型处理
- 用工作流生成或编辑图片、询问屏幕截图内容
- 在 Finder 里转录音频文件或将文本朗读出来

## 场景标签

`聊天机器人` `图像生成` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L1: # OpenAI Chat API Workflow for Alfred
> L3: 🎩 An Alfred workflow for using OpenAI's models. Ask a question in Alfred, or send text selected in another app, and 
> L13: You need Alfred 5 or 6 with the Powerpack, and an OpenAI API key.

## 星数曲线

```mermaid
xychart-beta
    title "yohasebe/openai-chat-api-workflow 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-14", "2026-12-24", "2026-12-27", "2026-12-30"]
    y-axis "stars" 317 --> 321
    line [318, 319, 320, 319, 319]
```

2026-12-01 318 → 2026-12-30 319（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b3e19d815ef1` · [字段定义](../../DATASET.md)*
