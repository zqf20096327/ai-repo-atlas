# ajvikram/asklens

⭐ 3 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/ajvikram/asklens) · 个人维护

**RayNeo iO 眼镜上向任意 LLM 语音提问的 rApp**

运行于 RayNeo 官方应用内的 rApp：眼镜语音转文字后，由手机通过 https 请求用户指定的 LLM 服务器，答案流式显示在镜片上。支持任何 OpenAI 兼容 /v1/chat/completions 端点，包括本地（Ollama/LM Studio/vLLM/llama.cpp）与云服务商。提供主屏（时钟/天气/计时器/清单）、免提交互、8 条上下文追问、推理内容隐藏、可选语音朗读（服务器需 /v1/audio/speech）。云端用预构建 rpk 安装，本地服务器需 Node 源码构建并经 Tailscale 暴露 https，Ollama 需附带代理。语音识别由 RayNeo 应用完成，项目自称处于早期状态，仅 Gemini 与 vLLM 经实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持任何 OpenAI 兼容 /v1/chat/completions 服务器（本地与云端）
- 答案流式显示在镜片上，带 8 条消息上下文的追问
- 计时器与清单语音指令在本地处理、不经过模型
- 内置 Ollama 代理与 Tailscale https 方案访问家用模型

## 适用场景

- 戴 RayNeo iO 眼镜时免提向家中本地模型提问
- 配置 OpenRouter/OpenAI 等 API key 随身问答
- 通过眼镜查看天气、计时器与待办清单

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Ask any LLM from RayNeo iO glasses. You talk, the answer streams onto the lens, and you pick the model:
> L9: The glasses send your words to AskLens on the phone, which asks your LLM over https and streams the answer back
> L24: It is an rApp: it runs inside the official RayNeo app and uses RayNeo's SDK. This project is not made or

## 星数曲线

```mermaid
xychart-beta
    title "ajvikram/asklens 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `364426b6eedf` · [字段定义](../../DATASET.md)*
