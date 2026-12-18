# bzdvdn/speckeep

⭐ 53 · Go · MIT · 推送 2026-12-11 · [GitHub](https://github.com/bzdvdn/speckeep) · [官网](https://bzdvdn.github.io/speckeep/) · 个人维护

**为 AI 编码 agent 提供 Proof Cards 任务化工作流的 CLI**

Go 编写的 CLI 工具，以「Proof Cards」方式管理编码 agent 的任务：每个交付物一张卡片（do.md 含 Goal/AC/tasks/proof），任务关闭需附 checked evidence（Proof: 行），CLI 提供 check/guard/archive 等确定性门禁，并附 GitHub Action 在 CI 中拦截不可关闭的特性。支持 19 个 agent 适配器，init 时向各 agent 的 skills 目录铺设技能文件。npm/原生安装脚本/Homebrew/Scoop/go install 多途径分发；项目自称结果上 agent 首次通过率提升、会话交接上下文成本降低（为项目自述）。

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

- 每个任务卡片要求 Proof: 证据行，check/archive 阻断无证据的已完成任务
- speckeep guard 作为 CI 门禁，PR 中机器可验证特性是否可关闭
- 19 个 agent 适配器（Claude Code、Codex、Cursor、aider 等），skills-first 铺设
- 支持从 OpenSpec/Spec Kit 导入迁移

## 适用场景

- 让 AI 编码 agent 在多会话之间保持需求与上下文一致
- 团队要求每个完成的任务附带可核验证据
- 在 CI 中强制检查 agent 工作是否满足验收标准
- 大规模多模块仓库中为 agent 维护模块上下文

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Proof Cards: task-first development for coding agents.** One card per deliverable, checked evidence for every clo
> L44: - **19 agent adapters** — Claude Code, Codex, Cursor, Copilot, OpenCode, aider, Amazon Q, Gemini, Jules, Cline, Dev
> L91: Agent support is **skills-first**: `speckeep init --agents opencode,claude` lays the 2.0 skill pack (`do`, `package

## 星数曲线

```mermaid
xychart-beta
    title "bzdvdn/speckeep 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18"]
    y-axis "stars" 39 --> 55
    line [40, 42, 43, 42, 54, 53, 53]
```

2026-12-03 40 → 2026-12-18 53（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5050d2acbc13` · [字段定义](../../DATASET.md)*
