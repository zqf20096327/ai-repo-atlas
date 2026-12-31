# modassarislam37/local-ai-hub

⭐ 3 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/modassarislam37/local-ai-hub) · 个人维护

**本地优先 AI 工作台：统一接入本地/云端模型并反馈微调**

本地优先的开源 AI 环境：发现本机的 Ollama、LM Studio、llama.cpp 等运行时，可选接入云厂商，统一编排到一个 127.0.0.1 上的私有 API 网关（OpenAI 与 Anthropic 兼容端点）。把模型转为带权限、记忆、工具的持久 agent，知识库以 FTS5 与本地嵌入检索并为回答附编号引用；从 👍/👎 评分自动挑选薄弱任务类型，用 mlx-lm 做 LoRA 微调并经考试晋升或回滚；所有调用记录进 SHA-256 哈希链台账。仅支持 macOS/Linux，需 Python 3.11–3.13 与 Node 20+，v0.2 早期软件，无 Windows 构建与 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 统一网关：OpenAI/Anthropic 兼容端点，路由本地与云端模型（fallback/round-robin）
- 知识库：FTS5 关键词与本地嵌入双路检索，RRF 融合，回答带编号引用
- Autopilot：评分定位薄弱任务类型，夜间 LoRA 微调，考试通过才晋升
- SHA-256 哈希链 append-only 台账，可验证每次调用与训练步骤

## 适用场景

- 把本地模型和订阅工具收敛到一个自己掌控的私有 API
- 在本地文档上构建带引用的知识库问答
- 用日常 👍/👎 反馈自动微调本地模型
- 需要可审计记录的本地 agent 运行环境

## 场景标签

`文档问答` `RAG` `微调` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L19: Local AI Hub is a local-first, open-source AI environment. It discovers the model runtimes on your machine
> L21: (Claude, GPT, Qwen, Gemini, DeepSeek, Groq, OpenRouter, Mistral, xAI), and orchestrates all of them behind one
> L86: |**API gateway**|OpenAI-compatible `/v1/models`, `/v1/chat/completions` and Anthropic-compatible `/v1/messages` (st

## 星数曲线

```mermaid
xychart-beta
    title "modassarislam37/local-ai-hub 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `e9c9466a3bdc` · [字段定义](../../DATASET.md)*
