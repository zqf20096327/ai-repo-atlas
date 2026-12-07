# mr-karan/hodor

⭐ 119 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/mr-karan/hodor) · 个人维护

**基于 LLM Agent 的 PR/MR 代码审查工具，输出结构化发现**

面向 GitHub PR、GitLab MR、Gitea/Forgejo PR 与本地 diff 的自动化代码审查工具。工作方式：检出变更后，向受限的 LLM agent 开放只读检查工具（git_diff/read/grep/find/ls），要求其返回结构化发现，再以行内评论、摘要评论或 stdout 输出。支持 --post 回帖、commit status、Code Quality 报告、增量审查与已修复线程确认；通过 ANTHROPIC/OPENAI/OPENROUTER 等 API key 配置模型，可经 npx、npm 全局安装或 Docker 镜像在 CI 中运行，并可推送 Prometheus 指标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 具备只读仓库检查工具集（git_diff/read/grep/find/ls）并输出结构化发现
- 支持 GitHub/GitLab/Gitea/Forgejo 与本地 diff（--local）四种审查入口
- 安全 profile（--profile security）、--focus 指令与 AGENTS.md/CLAUDE.md 项目约定加载
- CI 集成：Prometheus/VictoriaMetrics 指标推送、Grafana 面板、commit status 与增量审查

## 适用场景

- 在 CI 中自动审查每个 PR/MR 并以行内评论提交发现
- 推送前对本地未提交改动做预检审查
- 按 security profile 只报告安全漏洞
- 用 Grafana 看板跟踪各项目审查成本、token 用量与发现分布

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: > Agentic code reviewer for GitHub PRs, GitLab MRs, Gitea/Forgejo PRs, and local diffs.
> L5: Hodor checks out the change, gives an LLM agent confined inspection tools (`git_diff`, `read`, `grep`, `find`, `ls`)
> L23: export ANTHROPIC_API_KEY=sk-...     # Anthropic (default)

## 星数曲线

```mermaid
xychart-beta
    title "mr-karan/hodor 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-21", "2026-11-29", "2026-12-07"]
    y-axis "stars" 111 --> 120
    line [112, 115, 116, 117, 118, 119]
```

2026-11-07 112 → 2026-12-07 119（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `10d15886192d` · [字段定义](../../DATASET.md)*
