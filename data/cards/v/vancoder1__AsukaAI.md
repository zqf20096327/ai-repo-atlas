# vancoder1/AsukaAI

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/vancoder1/AsukaAI) · 个人维护

**本地离线语音 AI 陪伴应用：免按键对话、长期记忆、可改人设**

以 Ollama 运行本地语言模型的语音陪伴桌面应用：Moonshine 做流式语音识别，Smart Turn 判断用户说完没有，Silero VAD 处理打断与回声消除，Kokoro/Piper 合成语音，首句生成即开始朗读。每次对话存档，维护用户事实清单与日记式记忆，人设为一段可改写的系统提示词。支持文本模式、会话分离、TOML 覆盖式配置。默认模型约 5 GB 显存，无 GPU 可回退 CPU；语音与默认人设仅支持英文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免按键语音对话：说完自动应答，可随时打断且保留上下文
- 长期记忆：对话存档、用户事实清单与日记，带 token 限额滚动整理
- Ollama 库中任意模型可用，60+ 英文语音，人设一段文本即可改写
- 全离线运行，模型首次下载后无需联网

## 适用场景

- 在个人电脑上与本地 AI 进行免提语音聊天
- 需要陪伴应用记住此前谈话内容并延续上下文
- 在无网络环境下使用语音助手
- 通过改写系统提示词自定义 AI 的性格与说话方式

## 场景标签

`语音 Agent` `聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: Asuka hears you through the microphone, writes her answer with a language model running in Ollama and says it in her
> L22: - **Offline**: Speech recognition, the language model and the voice all run on your machine. Once the models are do
> L42: 3. Your words go to the model in **Ollama**, together with her personality, what she knows about you, her diary of 

## 星数曲线

```mermaid
xychart-beta
    title "vancoder1/AsukaAI 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-19"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-13 19 → 2026-12-19 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `51d45459726a` · [字段定义](../../DATASET.md)*
