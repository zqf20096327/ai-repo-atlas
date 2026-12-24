# nurettincoban/ai-prd-workflow

⭐ 321 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/nurettincoban/ai-prd-workflow) · [官网](https://nurettincoban.github.io/ai-prd-workflow/) · 个人维护 · 中文 README

**为 AI 编码代理提供需求漂移检查与 PRD 工作流提示**

仓库包含两部分：一个仅用标准库实现的 Python 脚本 trace-check.py 与 GitHub Action，通过提交 trace-lock.json 锁定每条需求的措辞，当需求被改写后 CI 会列出依赖它的规则、RFC 与测试并要求逐项重新确认；另有 11 个纯 markdown 提示词，安装为 Claude Code、Codex、Copilot、Cursor、Gemini CLI、OpenCode、Devin 的技能，从想法或现有代码生成 PRD、功能、规则、RFC 与评审。脚本本身不需要模型或 API key。README 自述不读 Spec Kit 的 specs/ 目录格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- trace-check.py 检测需求改写并追踪受影响的规则、RFC 与打标签测试
- 标准库实现，运行无需模型、token 或 API key
- 11 个 markdown 提示词安装为 7 类编码代理的技能
- 提供 GitHub Action 集成，在 pull request 上运行检查

## 适用场景

- 需求文档被修改后，让 CI 检出哪些代码和测试需要重读
- 用提示词从想法或现有代码库生成带稳定 ID 的 PRD 与 RFC
- 保护分支上防止规格文档被静默改动

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A lockfile for your spec. One Python script fails CI when a requirement is reworded after something was built on i
> L43: - **One script and a GitHub Action.** `trace-check.py` checks that the planning documents agree with each other, an
> L44: - **Eleven plain-markdown prompts**, installed as skills for Claude Code, Codex, Copilot, Cursor, Gemini CLI, OpenC

## 星数曲线

```mermaid
xychart-beta
    title "nurettincoban/ai-prd-workflow 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-12", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 316 --> 322
    line [319, 317, 318, 319, 320, 321, 321]
```

2026-11-25 319 → 2026-12-24 321（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d0ddd608f0a8` · [字段定义](../../DATASET.md)*
