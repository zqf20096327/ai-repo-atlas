# bzdvdn/speckeep

⭐ 54 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/bzdvdn/speckeep) · [官网](https://bzdvdn.github.io/speckeep/) · 个人维护

**为编码 agent 提供 Proof Cards 任务化开发流程的 CLI 工具**

用 Go 编写的 CLI 工具，为使用 AI 编码 agent 的团队提供基于文件的轻量流程：每个交付物一张 do.md 卡片（目标/验收标准/任务/Proof 证据），完成后由 speckeep check/guard/archive 机器校验，无证据不得关闭任务。提供 19 种 agent 适配器（skills-first 技能包写入各 agent 的 skills 目录）、CI 门禁 GitHub Action、OpenSpec/Spec Kit 迁移导入及归档/追溯命令。通过 npm、原生安装脚本、Homebrew、Scoop、go install 或源码构建分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 种编码 agent 适配器（Claude Code/Codex/Cursor 等），以 skill 包形式安装到各 agent 目录
- Proof: 证据机制——勾选任务必须附证据，check/guard/archive 强制校验
- speckeep guard CI 门禁 GitHub Action，PR 级验证功能可关闭性
- speckeep import 支持 OpenSpec/Spec Kit 包迁移

## 适用场景

- 使用 AI 编码 agent 时保持跨会话上下文与需求一致性
- 在 CI 中验证每个 PR 触及的功能都可关闭
- 将现有 OpenSpec/Spec Kit 项目迁移到 Proof Cards 流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **Proof Cards: task-first development for coding agents.** One card per deliverable, checked evidence for every clo
> L46: - **19 agent adapters** — Claude Code, Codex, Cursor, Copilot, OpenCode, aider, Amazon Q, Gemini, Jules, Cline, Dev
> L93: Agent support is **skills-first**: `speckeep init --agents opencode,claude` lays the 2.0 skill pack (`do`, `package

## 星数曲线

```mermaid
xychart-beta
    title "bzdvdn/speckeep 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-19", "2027-01-01"]
    y-axis "stars" 39 --> 55
    line [40, 42, 43, 42, 54, 53, 54, 54]
```

2026-12-03 40 → 2027-01-01 54（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `8571cfd9a0a9` · [字段定义](../../DATASET.md)*
