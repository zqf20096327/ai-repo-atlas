# marvis-ai/marvis

⭐ 33 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/marvis-ai/marvis) · [官网](https://getmarvis.com) · 组织维护

**隐私优先的桌面 AI 副驾，看屏听会并本地保存数据**

以半透明悬浮条常驻桌面的助手：可截取屏幕帧随提问发给 LLM 并流式返回 markdown 回答；Listen 模式双通道采集麦克风与系统音频，经流式语音转写生成带说话人标签的实录并每 5 轮滚动生成摘要；工具调用带批准卡片，并可作为本地 MCP 服务器向 Codex、Claude Code、Devin 暴露内置工具。数据（密钥、会话、转录）存于本机 ~/.marvis。采用 Tauri 2 + Rust + React，Rust 核心负责采集、音频、密钥与持久化；安装需从源码用 Bun + Rust 工具链构建。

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

- 截屏 + 提问 → 流式 markdown 回答，屏幕帧仅存内存环形缓冲
- 双通道会议采集：流式语音转写、说话人标签、滚动摘要
- 工具调用带批准卡片，可作为本地 MCP 服务器桥接 Codex/Claude Code/Devin
- 支持 OpenAI/Anthropic/Gemini/OpenRouter/Ollama 及 OpenAI 兼容端点的故障转移链

## 适用场景

- 截屏后直接向 AI 询问屏幕内容
- 记录会议并自动生成带说话人标签的实录与摘要
- 通过 Ollama 在本地无 API key 使用模型
- 让 Codex/Claude Code 借助 MCP 调用桌面工具

## 场景标签

`AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L16: Marvis is an always-available assistant that floats above your workspace as a
> L57: - **Bring your own model** — OpenAI, Anthropic, Gemini, OpenRouter,
> L31: - **Ask** — type a question or press `Cmd`/`Ctrl+Enter`; Marvis grabs

## 星数曲线

```mermaid
xychart-beta
    title "marvis-ai/marvis 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-14", "2026-12-17", "2026-12-26"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-27 31 → 2026-12-26 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ddae53b901b4` · [字段定义](../../DATASET.md)*
