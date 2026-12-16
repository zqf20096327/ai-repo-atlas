# clawplays/ospec

⭐ 381 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/clawplays/ospec) · [官网](https://ospec.ai) · 组织维护 · 中文 README

**面向 AI 编码代理的规格驱动协作框架与本地研发工作台**

Ospec 是一个规格驱动的 AI 协作框架，面向多开发者团队与单人 AI 编排工作室。它提供 L0–L3 四层渐进式知识库（按需加载以控制 token 消耗）、Change×Goal 双轨编排（任务树、拓扑执行波次、关键路径、手动门禁）、git worktree 隔离沙箱、文件冲突雷达与解耦评估器。它驱动已登录的本地 AI CLI（Claude Code、Codex、Gemini CLI 等）运行，不存储 LLM API key，无需手动 MCP JSON 配置。提供 npm 全局安装的 CLI 与预打包的 Web Workbench。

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

- L0–L3 四层知识库，支持从 Claude Code/Cursor/OpenSpec/Spec-Kit/ADR 等工作流无损迁移
- Change×Goal 双轨编排：任务树、执行波次、CPM 关键路径、手动门禁
- 驱动已登录本地 AI CLI，零 LLM API key、零手动 MCP JSON 配置
- 零拷贝 git worktree 隔离、多开发者冲突雷达与跨 CLI 盲评

## 适用场景

- 为团队 AI 编码流程建立规格驱动的任务与验证闭环
- 将已有 CLAUDE.md/AGENTS.md 等知识库迁移到统一分层结构
- 多人协作时检测文件冲突并分配、跟踪任务进度

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: **Ospec** (`@clawplays/ospec-cli`, command `ospec`) is a **Spec-Driven AI Collaboration Framework & Local-First R&D
> L35:  - **Non-Destructive Cross-Workflow KB Migration (`ospec kb migrate`)**: Converts **Claude Code (`CLAUDE.md`), Code
> L37:  - Run `ospec plan change` for fast fixes or `ospec plan spec` to compile stages, `L1 → L2 → L3` task trees, topolo

## 星数曲线

```mermaid
xychart-beta
    title "clawplays/ospec 星数(近 6 点)"
    x-axis ["2026-11-17", "2026-11-26", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-16"]
    y-axis "stars" 380 --> 394
    line [391, 392, 393, 392, 393, 381]
```

2026-11-17 391 → 2026-12-16 381（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `2beb8595dd15` · [字段定义](../../DATASET.md)*
