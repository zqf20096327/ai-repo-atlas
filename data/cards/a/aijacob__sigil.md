# aijacob/sigil

⭐ 5 · JavaScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/aijacob/sigil) · 个人维护

**为 Claude Code 提供多智能体编排、验收凭据与安全控制的 CLI**

sigil 是一个 CLI 工具（Claude Code 插件），把一个目标拆解为由多个 Claude Code 智能体并行执行的任务图：每个任务运行在独立 git worktree，由 sigil 自行执行项目的测试、lint 与类型检查，由未见过实现过程的独立 reviewer 审查，并对任务声明逐条核对证据，最终生成含哈希封印的可分享 receipt。内置预算上限、权限分层、提示注入防护、审计日志与 kill switch。要求 Node.js 20+、git 与 Claude Code CLI，经 npm 全局安装，默认支持 Claude Code，另支持 Codex 与本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每任务生成 receipt：diff、自身执行的检查、独立评审、声明核对，含哈希与审计日志
- --tournament 模式让 2-4 个智能体各自解题，由测试与评审选出结果
- 安全机制：工具调用 guard hook、策略即代码 policy.json、提示注入防护、合并前安全门
- 预算控制与 --max-budget-usd 硬上限，控制台展示花费与 kill switch

## 适用场景

- 让多个 AI 编码智能体并行完成功能开发，并要求可验证的测试与评审证据
- 从 GitHub issue 或失败的 CI 触发复现、修复与开 PR 的流程
- 对涉及认证、支付、迁移等敏感路径的自动化修改保留人工审批门

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: sigil turns one goal into a team of Claude Code agents that plan, build, test and review in parallel. Every task ru
> L80: Requirements: Node.js 20+, git, and the Claude Code CLI
> L167: **Integrations**: Claude Code plugin and MCP server · GitHub issues, failing CI runs, PR review comments and PRs (

## 星数曲线

```mermaid
xychart-beta
    title "aijacob/sigil 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-30 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `1f8a513f37ed` · [字段定义](../../DATASET.md)*
