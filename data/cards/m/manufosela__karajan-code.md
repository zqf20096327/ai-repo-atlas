# manufosela/karajan-code

⭐ 43 · JavaScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/manufosela/karajan-code) · [官网](https://karajancode.com) · 个人维护

**给 AI 编码代理装上治理层：TDD 优先、跨 AI 审查与 git 门禁**

Karajan 是运行在 AI 编码代理之上的开发治理环境：它为代理安装一套方法（先建卡、先写失败测试再写代码），并用 git 门禁强制执行——无另一 AI 对该 diff sha256 的批准 verdict，提交不得进入。机制包括提交前 SonarQube 静态扫描、跨 AI 审查与第三 AI 仲裁（安全发现不可覆盖）、RAG 代码库查询（本地 Ollama 或内置 ONNX 嵌入）、代理子进程最小权限、哈希链政策日志与三级强制层级。需 git 和至少一个代理 CLI；同步阻塞钩子目前仅 Claude Code 提供。npm/脚本安装，AGPL-3.0。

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

- pre-commit 门禁绑定跨 AI verdict 与 diff sha256，防止虚假通过
- 内置九个审查代理，配额耗尽自动切换并提示
- RAG 索引查询作为 MCP 工具接入代理（本地 Ollama 或内置 ONNX 嵌入）
- 三级政策强制（工具时/提交时/合并时）与哈希链审计日志

## 适用场景

- 让 AI 代理写代码的同时保持 TDD 流程与强制审查
- 多代理开发团队需要交叉审查与仲裁机制
- 防止个人数据或硬编码令牌随提交外泄
- 对已有项目以 git 门禁形式接入治理而不更换代理

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  The environment that governs AI-driven development — your agent orchestrates, Karajan governs.
> L15: Your AI agent (Claude Code, Codex, Copilot, Antigravity, Cursor…) writes the code. **Karajan governs how it happens
> L20: - **Deterministic first, then cross-AI review** — `kj review --staged` runs SonarQube on the changed files before a

## 星数曲线

```mermaid
xychart-beta
    title "manufosela/karajan-code 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-13", "2026-11-18", "2026-12-08"]
    y-axis "stars" 40 --> 44
    line [41, 42, 43, 43]
```

2026-11-08 41 → 2026-12-08 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `615efff1a840` · [字段定义](../../DATASET.md)*
