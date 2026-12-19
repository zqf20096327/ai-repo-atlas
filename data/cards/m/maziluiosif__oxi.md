# maziluiosif/oxi

⭐ 38 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/maziluiosif/oxi) · [官网](https://maziluiosif.github.io/oxi/) · 个人维护

**把多个编码 agent 订阅接入同一对话的桌面客户端**

以单个 Rust 二进制分发的桌面应用：将 Claude Code、Codex、Cursor、GitHub Copilot 等编码 agent 通过原生 CLI 或 ACP 接入同一工作区，支持对话中途切换 agent 并保留上下文。Orchestrator 模式由 lead agent 在隔离 git worktree 中并行调度多个 worker，配额不足时自动改路由。可通过受管理的 llama-server 运行本地 GGUF 模型，也可接入 OpenAI、OpenRouter 等托管 API。提供 /plan、/evidence、/learn 等斜杠命令、检查点回滚、内置 diff 编辑器与 Source Control 面板。支持 macOS、Linux、Windows、Android，MIT 许可，应用未经 Apple 公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话中途切换 agent 并保留上下文，Claude Code/Codex 走原生 CLI，其余经 ACP 接入
- Orchestrator 在隔离 git worktree 并行调度 worker agent，支持配额感知改路由
- 本地模型路径：自动安装 llama-server 并下载 HuggingFace GGUF 模型，LM Studio/Ollama/llama.cpp 亦可接入
- Evidence mode 捕获前后截图与检查结果并在回复下引用验证报告

## 适用场景

- 在同一个对话里混用已有的 Claude Code、Codex、Copilot 等订阅
- 把大任务拆给多个并行 agent 在不同 worktree 上协作
- 离线或隐私场景下在本机运行 GGUF 模型驱动编码 agent

## 场景标签

`编码 Agent` `AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Claude Code, Codex, Antigravity, Cursor, GitHub Copilot, OpenCode, and Muse Code in one workspace.
> L105:  Any provider, or all of them. Claude Code and Codex run directly on their native CLIs; Antigravity (<code>agy acp
> L156: |**Local HF / Remote HF**|Managed `llama-server` locally or on another machine over SSH|

## 星数曲线

```mermaid
xychart-beta
    title "maziluiosif/oxi 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-12-07", "2026-12-14", "2026-12-19"]
    y-axis "stars" 33 --> 39
    line [35, 34, 36, 37, 38, 38]
```

2026-11-20 35 → 2026-12-19 38（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5839d58e16b9` · [字段定义](../../DATASET.md)*
