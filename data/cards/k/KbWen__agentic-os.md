# KbWen/agentic-os

⭐ 252 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/KbWen/agentic-os) · [官网](https://www.kbwen.com/tags/agentic-os/) · 个人维护 · 中文 README

**给 AI 编码代理加门禁工作流与证据校验的治理框架**

面向 AI 编码代理的治理层：以 AGENTS.md 等规则文件接入 Claude Code、Codex、Cursor、Copilot 等代理，将任务按风险分级走 plan/build/review/test/ship 等门禁阶段；实际强制力来自安装器输出的 git hook 与 CI 任务——凭据扫描、测试运行记录、validate.sh 校验代理工作日志中阶段与证据是否缺失（不识别伪造记录）。附带按阶段自动挂载的 13 个检查清单、跨会话工作日志与交接块、分支单写者锁。shell 脚本安装，支持 Windows/无 Python 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 凭据扫描 pre-commit hook 与 CI 凭据/SAST 门禁
- validate.sh 校验工作日志中阶段与证据完整性（不检测伪造）
- 按风险分级五类任务路径（tiny-fix 至 architecture-change）
- 13 个按阶段自动挂载的技能清单与跨会话工作日志/交接

## 适用场景

- 让 AI 编码代理在提交前必须留下测试与审查证据
- 多个 AI 会话/多人代理共同维护同一仓库时防止工作日志冲突
- 在 CI 中强制凭据扫描与结构校验作为必需检查

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6:  A governance-first layer for AI coding agents — guardrails and a gated workflow for Claude Code, Codex, Cursor, Cop
> L64: The second row is the part a rules file can't reach: `validate.sh` parses each task's work log and fails if a requi

## 星数曲线

```mermaid
xychart-beta
    title "KbWen/agentic-os 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-24"]
    y-axis "stars" 241 --> 253
    line [242, 243, 244, 246, 248, 249, 248, 249, 250, 251, 252, 252]
```

2026-11-25 242 → 2026-12-24 252（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a827186fcf48` · [字段定义](../../DATASET.md)*
