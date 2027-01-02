# IsThatYou/auto-bench-audit

⭐ 18 · HTML · MIT · 推送 2026-11-23 · [GitHub](https://github.com/IsThatYou/auto-bench-audit) · [官网](https://autobenchaudit.com) · 个人维护

**给 LLM/Agent 基准做自动审计的 pipeline，找出题目与评测缺陷**

以 agent 子进程形式审计 LLM 与 Agent 基准：在单一协议下执行基准级审计、证据归一化采集（异质工件转为统一 task manifest）与逐任务审计，输出含 claim、severity、证据文件路径与修复建议的结构化 findings。本身不调用模型 API，而是启动 claude/codex/cursor 等 agent CLI 作为子进程执行判断。覆盖 static-QA、patch-based 与 agentic 三类基准，支持单仓库一键审计与批量流水线、失败重试与续跑。需要 Python 3.12+ 与 uv，另附论文与可浏览的审计结果网站。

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

- 三阶段审计：基准级审计 → 证据采集归一化 → 逐任务结构化 findings
- 不直接调用模型 API，以 claude/codex/cursor agent CLI 为子进程执行
- 支持 static-QA 与 agentic 基准（HLE、SWE-bench、Terminal-Bench 等）
- 批量流水线支持失败重试、断点续跑与共享 finding 标记

## 适用场景

- 发布基准前自动检查题目歧义与评测脚本缺陷
- 批量审计多个公开基准仓库并生成结构化报告
- 用 Claude Code/Codex 在基准目录内直接触发审计

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: **`auto-bench-audit`** (ABA) is an agentic pipeline that audits LLM and agent benchmarks for task ambiguity, enviro
> L23: ABA does not call a model API itself. It starts an agent command-line tool as a subprocess, so one of these must be

## 星数曲线

```mermaid
xychart-beta
    title "IsThatYou/auto-bench-audit 星数(近 3 点)"
    x-axis ["2026-12-04", "2027-01-01", "2027-01-02"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-04 17 → 2027-01-02 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a45f83063545` · [字段定义](../../DATASET.md)*
