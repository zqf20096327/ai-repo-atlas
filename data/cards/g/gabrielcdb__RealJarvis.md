# gabrielcdb/RealJarvis

⭐ 16 · Python · 推送 2026-12-07 · [GitHub](https://github.com/gabrielcdb/RealJarvis) · 个人维护

**基于语音的 AI 助手：对话并执行系统操作**

以 Python 编写的语音对语音助手实验项目：通过 whisper 做语音识别、ChatGPT 生成回复、pyttsx3/gTTS/ElevenLabs 做语音合成，除对话外还可执行关闭自身、静音/取消静音等系统操作，并支持自定义由 GPT 触发的方法。需配置 OpenAI API key（可选 ElevenLabs），作者声明其为实验性质、非成品，运行成本较高，且项目已不再维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- whisper 语音识别支持 96 种语言
- 可选 pyttsx3、gTTS、ElevenLabs 三种语音合成
- 支持自定义方法，由 GPT 检测并触发执行
- API key 本地存储并加入 git 忽略

## 适用场景

- 用语音与 AI 助手进行多语言对话
- 让语音指令触发本机操作
- 体验语音到语音助手的搭建流程

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L4: A working Speech to Speech AI assistant that can interact with you, manage your system, and more!
> L25:  -Chatting
> L100:  You can create custom methods, to run when GPT detect them!

## 星数曲线

```mermaid
xychart-beta
    title "gabrielcdb/RealJarvis 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2027-01-01 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `26d42572fd3b` · [字段定义](../../DATASET.md)*
