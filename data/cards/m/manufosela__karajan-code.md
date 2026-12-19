# manufosela/karajan-code

⭐ 46 · JavaScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/manufosela/karajan-code) · [官网](https://karajancode.com) · 个人维护

**为 AI 编码 agent 提供流程治理：TDD、交叉评审与 git 门禁**

一个 Node.js CLI 工具（npm 包 @karajan-family/code），在 AI agent（Claude Code、Codex、Cursor 等）写代码的项目中安装并强制执行开发方法：任务先建卡、测试先行、提交前由另一个 AI 基于精确 diff 交叉评审（pre-commit 门禁）、第三方 AI 仲裁分歧、codebase RAG 查询、MCP 工具集成、隐私/密钥泄露扫描与确定性 Sentinel 监督。要求 git 和至少一个 agent CLI，两个 agent 可交叉评审，三个可仲裁；同步阻断钩子目前仅 Claude Code 支持，其他宿主降级为 git 门禁层。AGPL-3.0 许可。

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

- pre-commit 交叉 AI 评审门禁：评审结论绑定 diff 的 sha256，无批准结论提交被拒
- codebase RAG 查询 `kj rag query`，支持本地 Ollama 或内置 ONNX 嵌入器
- 九个内置评审 agent，配额耗尽自动切换并提示候选层级（免费/订阅/本地）
- 三层策略执行：工具时（仅 Claude Code）、提交时（任意宿主）、合并时（CI）

## 适用场景

- 让 Claude Code/Codex 等 agent 写代码时强制走 TDD 与交叉评审流程
- 防止 agent 在无卡、无测试、无评审结论的情况下提交代码
- 多 agent 并行任务时用 worktree 隔离各任务车道
- 审计 agent 可访问的 MCP 与敏感数据出站边界

## 场景标签

`多智能体` `代码审查` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L15: Your AI agent (Claude Code, Codex, Copilot, Antigravity, Cursor…) writes the code. **Karajan governs how it happens
> L20: - **Deterministic first, then cross-AI review** — `kj review --staged` runs SonarQube on the changed files before a
> L93: Synchronous blocking hooks exist today only in Claude Code. That makes the supported setup explicit: **to guarantee

## 星数曲线

```mermaid
xychart-beta
    title "manufosela/karajan-code 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 42 --> 47
    line [43, 46, 45, 46, 46]
```

2026-11-20 43 → 2026-12-19 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `cccc9695e60b` · [字段定义](../../DATASET.md)*
