# manufosela/karajan-code

⭐ 46 · JavaScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/manufosela/karajan-code) · [官网](https://karajancode.com) · 个人维护

**为 AI 编码代理提供 TDD 方法、跨 AI 审查与 git 门禁的治理环境**

面向使用 AI 编码代理的开发者，Karajan Code 在代理写代码的同时以方法与门禁约束流程：任务先建卡到看板（Linear/HU Board/Trello/Jira 等），先写失败测试再实现；提交前先跑 SonarQube 静态检查，再由另一个 AI 对 diff 的 sha256 绑定裁决，无批准裁决则提交被拒绝，第三方 AI 仲裁分歧。提供本地 RAG 索引（MCP 工具）、代理最小权限环境、隐私扫描、Sentinel 回合内监督与 Steward 保证过期检查。需 git 与至少一个 AI 代理 CLI；同步阻断钩子目前仅 Claude Code 支持。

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

- 跨 AI 审查：审查者与写代码者必须不同，裁决绑定 diff sha256，pre-commit 门禁强制执行
- 八个内置审查代理（Claude Code、Codex、Copilot、Qwen、Aider 等），配额耗尽自动切换
- 本地 RAG 索引作为 MCP 工具接入，支持本地 Ollama 或内置 ONNX 嵌入器
- 三层策略执行（工具时/提交时/合并时），安全类规则不可豁免

## 适用场景

- 团队用 AI 代理写代码时强制 TDD 与跨 AI 审查流程
- 阻止携带个人数据或硬编码令牌的提交进入仓库
- 为无看板流程的项目引入任务卡片与 ADR 管理
- CI 中以非交互模式运行带门禁的代理流水线

## 场景标签

`代码审查` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L15: Your AI agent (Claude Code, Codex, Copilot, Antigravity, Cursor…) writes the code. **Karajan governs how it happens
> L20: - **Deterministic first, then cross-AI review** — `kj review --staged` runs SonarQube on the changed files before a
> L74: Requires git and at least one AI agent CLI — two enables cross-AI review; three enables arbitration. The npm route 

## 星数曲线

```mermaid
xychart-beta
    title "manufosela/karajan-code 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-16", "2026-12-18", "2027-01-01"]
    y-axis "stars" 42 --> 47
    line [43, 46, 45, 46, 46]
```

2026-12-02 43 → 2027-01-01 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b1a71f9de8c8` · [字段定义](../../DATASET.md)*
