# yylo-dev/yylo

⭐ 69 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/yylo-dev/yylo) · [官网](https://yylo.dev) · 个人维护

**为开发者编排 AI 编码代理的命令行工具**

YYLO 是一个命令行编排器，用于管理编码代理的可重复工作流与带回执的仓库变更，面向需要快速代理循环的开发者与需要类型化任务、校验、合并和发布就绪边界的项目运维者。机制包括：`yylo`/`yy` 双等价入口、`ypl` 交互式终端会话、迭代与外层循环双重边界（`-i`/`-n`）、`flow.yaml` 工作流契约、机器可读的 JSON/NDJSON 输出通道、Git 原生的 Ledger 记录存储与 Benchmark 评测包（分别独立安装、委托调用），以及可版本化安装的七个 agent 技能。前置要求 Node.js ≥20.10、npm、Git；模型凭据与代理本体需另行安装配置。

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

- 编排编码代理工作流：迭代上限、外层 loop、flow.yaml 可复用工作流
- 回执驱动的变更验证：watch receipt、content-addressed evidence、受保护的 merge 命令
- 机器可读输出：task/merge/integration 命令支持 --format json|ndjson --raw
- Ledger 与 Benchmark 为独立 CLI，通过委托调用且严格校验版本

## 适用场景

- 用命令行循环驱动编码代理小步实现并通过测试校验
- 为团队定义可重复的类型化任务、校验与合并发布流程
- 以 JSON/NDJSON 输出把代理编排接入 CI/自动化脚本

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: YYLO is a command-line orchestrator for coding agents, repeatable workflows, and receipt-backed repository changes. 
> L113: |Agent run|`yy pi`, `yy start`, and the agent aliases listed by `yy --help`|Provider credentials and model availab
> L131: Install the coding agent you intend to use and configure its provider credentials separately. Pi is optional and s

## 星数曲线

```mermaid
xychart-beta
    title "yylo-dev/yylo 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-12-12"]
    y-axis "stars" 65 --> 70
    line [66, 67, 68, 69, 69]
```

2026-11-13 66 → 2026-12-12 69（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `75a691c2758e` · [字段定义](../../DATASET.md)*
