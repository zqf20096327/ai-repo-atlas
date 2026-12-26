# mezbaul-h/june

⭐ 788 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/mezbaul-h/june) · 个人维护

**全本地运行的语音聊天机器人：语音识别+本地LLM+语音合成**

june 是一个本地语音聊天机器人，组合 Ollama（语言模型）、Hugging Face Transformers（语音识别）与 Coqui TTS Toolkit（语音合成），数据不发送到外部服务器。提供文本/语音四种输入输出组合，默认为语音进语音出，无需唤醒词，静默 3 秒即处理输入。通过 JSON 配置文件自定义三类模型的名称与运行设备（cpu/cuda/mps），可禁用语音识别或合成以切换纯文本模式，支持约 1 分钟音频片段的语音克隆，也可通过 OLLAMA_HOST 环境变量接入远程 Ollama 实例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音识别、语言模型对话、语音合成全流程本地运行
- 语音输入无需唤醒命令，静默 3 秒自动处理
- JSON 配置文件自定义 LLM/STT/TTS 模型与设备（cpu/cuda/mps）
- 支持 Coqui TTS 语音克隆与远程 Ollama 实例

## 适用场景

- 在本机搭建隐私优先的语音助手
- 用自己的声音片段克隆定制语音输出
- 将语音交互切换为纯文本模式使用

## 场景标签

`聊天机器人` `语音 Agent` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L9: **june** is a local voice chatbot that combines the power of Ollama (for language model capabilities), Hugging Face 
> L64: This will use llama3.1:8b-instruct-q4_0 for LLM capabilities, openai/whisper-small.en for speech recognition, and `

## 星数曲线

```mermaid
xychart-beta
    title "mezbaul-h/june 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-26"]
    y-axis "stars" 787 --> 789
    line [788, 788]
```

2026-12-18 788 → 2026-12-26 788（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6e5dad989acd` · [字段定义](../../DATASET.md)*
