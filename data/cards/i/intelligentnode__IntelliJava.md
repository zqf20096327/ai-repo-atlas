# intelligentnode/IntelliJava

⭐ 64 · Java · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/intelligentnode/IntelliJava) · [官网](https://show.intellinode.ai/) · 个人维护

**Java 库：用少量代码接入文本/图像/语音生成模型**

IntelliJava 是一个 Java 库，提供 RemoteLanguageModel、RemoteImageModel、RemoteSpeechModel、Chatbot 等类，向 OpenAI（ChatGPT、GPT3、DALL·E）、Cohere.ai、Google AI（DeepMind 语音模型）发送输入并接收生成的文本、图像或音频。通过 Maven Central 发布 0.8.2 版本，也提供 jar 下载（需手动添加 Gson 依赖）。README 首行声明该项目为 Legacy、已不再维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供语言模型、图像生成、文本转语音、Chatbot 四类远程模型调用类
- 支持 OpenAI、Cohere.ai、Google AI 三类模型接入
- 发布至 Maven Central，并提供 Maven/Gradle/Kotlin Gradle 三种依赖方式

## 适用场景

- 在 Java 项目中调用 ChatGPT 生成文本
- 用 Java 代码调用 DALL·E 生成图像
- 用 Java 调用 DeepMind 语音模型做文本转语音

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L20: Intelligent java (IntelliJava) is the ultimate tool to integrate with the latest language models and deep learning 
> L22: The supported models:
> L23: - **OpenAI**: Access ChatGPT, GPT3 to generate text and DALL·E to generate images. OpenAI is preferred for quality 

## 星数曲线

```mermaid
xychart-beta
    title "intelligentnode/IntelliJava 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 63 --> 65
    line [64, 64]
```

2026-12-21 64 → 2026-12-23 64（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4ae0e0a2c95d` · [字段定义](../../DATASET.md)*
