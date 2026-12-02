# moooossee/moose

⭐ 68 · Rust · GPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/moooossee/moose) · [官网](https://moooossee.github.io/) · 个人维护

**Linux 桌面本地与云端 AI 聊天客户端**

面向 Linux 的原生 GTK4/libadwaita 聊天应用：可浏览并下载本地模型，本地推理由其托管的 Ollama 完成，也可选用 Ollama Cloud、OpenRouter、Groq、OpenAI、Anthropic、Gemini 等云端提供方。支持在对话中附加图片、PDF、文本、Markdown 或代码，并维护可检索的本地文档库；聊天记录与草稿保存在本机，可导出。提供 Local Only 模式阻止远程推理，云端请求需用户确认；API 密钥存于桌面 keyring。Flatpak 发布，也可源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 应用内浏览并下载本地模型，Flatpak 版可代为安装并托管 Ollama
- 支持附加图片、PDF、文本、Markdown、代码进行对话
- Local Only 模式阻止远程推理，远程请求需逐次确认
- API 密钥保存在桌面 keyring，聊天记录与草稿本地保存

## 适用场景

- 在 Linux 上离线与本地模型聊天
- 就本地文档与图片向模型提问
- 在本地优先与云端提供方之间切换使用

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L7: Moose lets you chat with local AI models or an optional cloud provider in a native
> L29: - **Choose your connection.** Use Ollama managed by Moose, an existing Ollama instance,
> L44: Chats and your document library are stored on your computer. Local model inference

## 星数曲线

```mermaid
xychart-beta
    title "moooossee/moose 星数(近 14 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02"]
    y-axis "stars" 45 --> 70
    line [49, 50, 51, 53, 47, 61, 62, 61, 62, 64, 65, 66, 67, 68]
```

2026-10-30 49 → 2026-12-02 68（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6811e0bec4b3` · [字段定义](../../DATASET.md)*
