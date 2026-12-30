# azmym/gemini-mcp

⭐ 15 · Python · MIT · 推送 2026-09-22 · [GitHub](https://github.com/azmym/gemini-mcp) · 个人维护

**把 Gemini/Imagen/Veo 能力接入 Claude Code 的 MCP server**

将 Google AI Studio API 封装为 13 个 MCP 工具的 Python server，供 Claude Code 或其他 MCP 兼容客户端调用，覆盖文本生成、图像生成、Veo 异步视频、Lyria 音乐、TTS、代码沙盒执行、Google Search 带引用的问答、多模态文件分析与多轮会话。仅需一个 Google AI Studio API key，无需 Vertex AI 账号或 Anthropic API key；每个工具可按调用覆盖模型，视频生成采用 start-then-poll 模式避免 stdio 阻塞。依赖 Python 3.11+ 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个 MCP 工具覆盖文本/图像/视频/音乐/TTS/代码执行/搜索接地/文件分析
- 每个工具接受 model 参数，支持按调用或全局环境变量切换模型
- Veo 视频生成为异步 long-running operation，start-then-poll 不阻塞 stdio
- 一条 uvx 命令安装并注册到 Claude Code

## 适用场景

- 在 Claude Code 里直接调用 Gemini 做文本、图像与视频生成
- 让 Gemini 分析本地 PDF/音频/视频文件并回答问题
- 需要带 Google Search 引用的实时问答
- 用 Gemini 沙盒执行 Python 代码并取回输出

## 场景标签

`图像生成` `语音合成` `视频生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L53: `gemini-mcp` wraps the Google AI Studio API as a set of MCP tools, making Gemini, Imagen, and Veo models directly c
> L22: claude mcp add gemini -s user -e GEMINI_API_KEY=<your-key> -- uvx --from git+https://github.com/azmym/gemini-mcp ge

## 星数曲线

```mermaid
xychart-beta
    title "azmym/gemini-mcp 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-24", "2026-12-28", "2026-12-30"]
    y-axis "stars" 10 --> 16
    line [11, 14, 15, 14, 15, 15]
```

2026-12-10 11 → 2026-12-30 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `960e537754ec` · [字段定义](../../DATASET.md)*
