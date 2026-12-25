# vincx2000/opendreams

⭐ 12 · Python · MIT · 推送 2026-05-10 · [GitHub](https://github.com/vincx2000/opendreams) · 个人维护

**为 AI agent 做会话记忆固化的开源工具，写入 AGENTS.md**

OpenDream 是运行在 agent 会话之间的记忆固化流水线：通过适配器读取 Claude Code、Aider 或任意 JSONL 格式的会话历史，Stage 1 逐会话生成结构化反思，Stage 2 跨周期将多条反思合并为对长期记忆的增/改/弃提案，再以幂等标记写入项目的 AGENTS.md 供下一会话读取。数据存于本地 SQLite，LLM 后端可自选（OpenAI 兼容或 Anthropic 原生），无 SaaS。目前为 v0，无 PyPI 包需源码安装，无动态检索（v0.5 计划 MCP 服务）。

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

- 三阶段流水线：trace → reflect → consolidate → memory，适配器可自定义（约 50 行）
- 输出到 AGENTS.md 幂等标记区，Cursor/Codex/Copilot 等原生读取；Claude Code 可用符号链接
- 双后端 LLM 客户端：OpenAI 兼容（含 Ollama/vLLM 等）与 Anthropic 原生，Reflect/Dream 可分设模型
- 附带 15 任务两遍式评测方法，v0.0.2 报告 +4.0pp 聚合提升且零回归

## 适用场景

- 让编码 agent 从自身历史会话中沉淀经验到项目记忆文件
- 在 Claude Code、Aider、Cursor 等多个工具间共享一份固化记忆
- 本地运行、不上传会话数据的前提下做记忆管理

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: OpenDream brings that pass to any agent stack and any model: record sessions
> L73: - **Consolidate (Stage 2 — the "dream").** One LLM call per cycle takes N
> L76: - **Memory.** A versioned store. Every dream produces a diff. Export to
> L101: OpenAI-compatible local model (Ollama, vLLM, Together, Groq, Fireworks); see

## 星数曲线

```mermaid
xychart-beta
    title "vincx2000/opendreams 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-02 10 → 2026-12-25 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `acdc00498acb` · [字段定义](../../DATASET.md)*
