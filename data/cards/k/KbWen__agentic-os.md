# KbWen/agentic-os

⭐ 246 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/KbWen/agentic-os) · [官网](https://www.kbwen.com/tags/agentic-os/) · 个人维护 · 中文 README

**AI 编码 agent 的治理层：强制门控工作流与证据校验**

面向 AI 编码 agent 的治理框架，提供五步门控工作流（plan/build/review/test/ship 按风险分级为五类路径），通过 git hook、CI 与本地校验器强制检查：凭据扫描拦截泄漏密钥，validate.sh 读取 agent 写下的工作日志并在阶段或证据缺失时失败，record_test_run.py 记录测试退出码与代码指纹。自带 14 个按任务类型自动挂载的技能清单与跨会话工作日志。限制：全新安装默认不运行任何检查，需手动启用 hook；校验器只捕获日志缺口，不识别伪造记录。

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

- 五级风险分级的门控工作流（tiny-fix 至 architecture-change）
- 凭据扫描 pre-commit hook 与测试指纹记录（record_test_run.py）
- 14 个按任务类型自动挂载的技能清单
- 跨会话工作日志与单写者锁定的多 agent 协作支持

## 适用场景

- 防止 AI agent 在无测试证据时宣称完成并交付
- 拦截泄漏密钥进入 git 历史
- 多人/多 agent 共享仓库时的会话交接与冲突防护

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L6:  A governance-first layer for AI coding agents — guardrails and a gated workflow for Claude Code, Codex, Cursor, Cop
> L19:  It checks the evidence behind what your AI coding agent claims — secrets and tests in your git hooks and CI, phase
> L54: A rules file — Cursor Rules, a plain `AGENTS.md` — is a prompt the agent can ignore. Agentic OS keeps that discipli

## 星数曲线

```mermaid
xychart-beta
    title "KbWen/agentic-os 星数(近 20 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30"]
    y-axis "stars" 216 --> 248
    line [220, 222, 223, 224, 225, 218, 229, 232, 233, 234, 235, 236, 237, 238, 239, 240, 242, 243, 244, 246]
```

2026-10-28 220 → 2026-11-30 246（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `90a9468f603f` · [字段定义](../../DATASET.md)*
