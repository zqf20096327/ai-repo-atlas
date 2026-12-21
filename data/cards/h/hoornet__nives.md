# hoornet/nives

⭐ 24 · TypeScript · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/hoornet/nives) · [官网](https://hoornet.github.io) · 个人维护

**Home Assistant 的持久记忆 AI 助手插件：语音/文本控制家居**

以 Home Assistant add-on 形式安装的 AI 助手，通过 HA Assist 支持语音与文本对话，持久保存用户偏好、习惯、设备昵称与传感器基线于本地 SQLite 数据库。可跨多个传感器历史做归因推理、以自然语言创建和编辑自动化（服务端强制确认后生效）、作为 AI Task 提供方被自动化调用。需用户自备模型密钥（Anthropic/OpenAI/OpenRouter/Mistral 或本地 Ollama），模型须支持 function/tool calling；仅支持 HA OS/Supervised 的 amd64/aarch64，需 8k 以上上下文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨对话持久记忆存储于本地 SQLite，重启保留，可按确认删除
- 自然语言创建/编辑 HA 自动化，服务端强制确认并预先警示风险
- 兼容任意 Assist 管线，可自动重开麦克风实现追问
- 支持本地 Ollama 模型实现数据不出户

## 适用场景

- 用一句话让助手创建或调整家居自动化
- 跨传感器追问空气异常等问题的原因
- 让助手记住设备昵称与偏好，免去重复说明

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7:  Nives (pronounced Nee-wes - traditional Slovenian female name) is an AI assistant for Home Assistant that remembers
> L40: - **Runs on your own key.** Anthropic, OpenAI, OpenRouter, Mistral, or a local Ollama model. Whichever you pick, th
> L96: You need Home Assistant OS or Supervised (the add-on store), on amd64 or aarch64. A Raspberry Pi 4/5 is fine. Runni

## 星数曲线

```mermaid
xychart-beta
    title "hoornet/nives 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-03", "2026-12-21"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-22 23 → 2026-12-21 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `2be9f9d4eb52` · [字段定义](../../DATASET.md)*
