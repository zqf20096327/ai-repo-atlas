# manufosela/karajan-code

⭐ 46 · JavaScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/manufosela/karajan-code) · [官网](https://karajancode.com) · 个人维护

**为 AI 编码 agent 提供流程治理的工具：TDD、跨 AI 审查与 git 门禁**

一个通过 npm/脚本安装的开发环境治理工具（Node.js CLI：kj），让用户的 AI agent（Claude Code、Codex、Copilot、Cursor 等）写代码，Karajan 负责执行方法：任务先建卡、先写失败测试、提交前由另一个 AI 审查 diff（结论绑定 diff 的 sha256），第三方 AI 仲裁分歧，git hooks 使未经批准的提交无法进入。支持 RAG 代码库问答（本地 Ollama 或内置 ONNX 嵌入器）、并行 worktree、隐私扫描与策略分层（工具时/提交时/合并时）。需 git 和至少一个 agent CLI；两个实现跨 AI 审查，三个实现仲裁。同步阻塞 hooks 目前仅 Claude Code 提供。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pre-commit 门禁：无已批准的跨 AI 审查结论则提交不进入
- 八个内置审查 agent，配额耗尽时自动切换并列出候选
- 确定性 Sentinel/监督器（零 LLM）阻止带违规的回合结束
- kj rag query 本地代码库问答，经 MCP 作为原生工具接入

## 适用场景

- 让 AI agent 写代码的同时保证先写失败测试再实现
- 要求每次提交都由另一个 AI 审查 diff 后才能进入
- 对 agent 子进程做最小权限与敏感信息出站审计

## 场景标签

`代码审查` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L15: Your AI agent (Claude Code, Codex, Copilot, Antigravity, Cursor…) writes the code. **Karajan governs how it happens
> L20: - **Deterministic first, then cross-AI review** — `kj review --staged` runs SonarQube on the changed files before a

## 星数曲线

```mermaid
xychart-beta
    title "manufosela/karajan-code 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-25"]
    y-axis "stars" 42 --> 47
    line [43, 46, 45, 46, 46]
```

2026-11-26 43 → 2026-12-25 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2bb70a44a448` · [字段定义](../../DATASET.md)*
