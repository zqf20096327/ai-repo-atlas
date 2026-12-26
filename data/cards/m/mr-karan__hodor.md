# mr-karan/hodor

⭐ 123 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/mr-karan/hodor) · 个人维护

**用 LLM agent 自动审查 GitHub/GitLab 代码变更的开发者工具**

Hodor 以 npm 包与 Docker 镜像分发，面向希望自动审查代码变更的开发团队。它检出待审变更，为受限的 LLM agent 提供只读仓库检查工具（git_diff/read/grep/find/ls），要求其产出结构化发现，再以内联评论与总结贴回 PR/MR 或本地打印。支持 Anthropic/OpenAI/Bedrock/OpenRouter 等模型、CI 指标推送（Prometheus/VictoriaMetrics）、安全审查 profile、增量审查与已修复线程确认；新发现仅限被审的 diff 范围。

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

- Agent 配备只读检查工具跨文件分析变更，输出结构化发现
- 支持 GitHub PR、GitLab MR、Gitea/Forgejo PR 及本地 git diff 审查
- 通过 AGENTS.md/CLAUDE.md 加载项目代码规范作为审查指引
- CI 集成：提交状态、Code Quality 报告、Prometheus 指标推送与失败阈值

## 适用场景

- PR 合并前自动生成代码审查评论
- CI 流水线中按 P0-P3 优先级门禁审查结果
- 推送前用 --local 审查本地未提交改动
- 用 security profile 只报告安全漏洞发现

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: > Agentic code reviewer for GitHub PRs, GitLab MRs, Gitea/Forgejo PRs, and local diffs.
> L5: Hodor checks out the change, gives an LLM agent confined inspection tools (`git_diff`, `read`, `grep`, `find`, `ls`)
> L77: |`--model`|`anthropic/claude-opus-5-5`|LLM model as `provider/model-id`. Tested: Anthropic, OpenAI, Bedrock, OpenRo

## 星数曲线

```mermaid
xychart-beta
    title "mr-karan/hodor 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-07", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 116 --> 124
    line [117, 118, 119, 120, 121, 122, 123, 123]
```

2026-11-27 117 → 2026-12-26 123（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cadece2deead` · [字段定义](../../DATASET.md)*
