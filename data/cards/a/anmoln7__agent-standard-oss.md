# anmoln7/agent-standard-oss

⭐ 19 · Shell · MIT · 推送 2026-12-27 · [GitHub](https://github.com/anmoln7/agent-standard-oss) · [官网](https://anmoln7.github.io/agent-standard-oss/) · 个人维护

**让 AI 编码 agent 指令文件保持单一来源与准确性的规范+工具**

一套约定与配套 bash 工具，用于组织 AI 编码 agent 读取的指令文件（AGENTS.md/CLAUDE.md），使其随代码库变更保持同步：AGENTS.md 为唯一来源，CLAUDE.md 通过 @AGENTS.md 引用或符号链接复用；附带 docs/solutions/ 修复日志、Keep in sync 同步块、SessionStart 自愈钩子、密钥扫描与历史审计、多模型路由策略等。提供 curl 一键安装脚本、git clone 源码方式与 Claude Code 插件，并可作为 GitHub Action 在 CI 中执行合规检查（L0–L3 成熟度评分）。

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

- AGENTS.md 单一来源 + CLAUDE.md @include 复用机制
- adopt 向导生成 0/6 检查评分卡，--json 输出供 CI 门禁
- pre-commit 密钥扫描与全历史密钥审计（bin/secrets-audit）
- 跨 harness：同时服务 Claude Code、Codex、Cursor、Gemini

## 适用场景

- 仓库同时存在 AGENTS.md 与 CLAUDE.md 导致规则漂移时统一来源
- 团队希望以 CI 门禁方式约束 agent 指令文件合规
- 多账号/多模型工作流下规范提交身份与模型路由

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L25: agent-standard is a small, opinionated convention for structuring the instruction
> L68: agent-standard is **cross-harness** — a *harness* is whichever tool runs your agent
> L181: This repo doubles as a GitHub Action that runs the `adopt --check` scorecard and

## 星数曲线

```mermaid
xychart-beta
    title "anmoln7/agent-standard-oss 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-01 19 → 2026-12-30 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7bc85debcfda` · [字段定义](../../DATASET.md)*
