# Wilson1030/RigLock

⭐ 50 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Wilson1030/RigLock) · [官网](https://wilson1030.github.io/RigLock/) · 个人维护

**为编码 agent 提供 8 层编排与 0-token Git 护栏的本地工具**

RigLock 是一个本地优先的 CLI 工具，为 Claude Code、Codex CLI、Cursor 等编码 agent 提供防护：将工作按 8 个确定性层级路由（编排/侦察/轻构建/构建/核心/验证/审计/外部研究），强制冷启动验证使作者无法批准自己的派发，并以 HMAC-SHA256 签名绑定派发与裁决。运行 0-token 静态检查（Python AST 规则、反作弊守卫、自定义 diff 规则），默认不强制 Git hooks，默认零遥测。需 Python 3.10+ 与 Git，Node.js 18+ 仅交互 TUI 可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 层确定性任务路由，按已配置提供商数量切换求解模式
- 冷启动反自批准：author_dispatch_id != verifier_dispatch_id 强制校验
- 0-token 静态检查含 AST 规则、反作弊守卫与变异探测
- 支持 GitHub Actions 中以 check/ci-verify 两种模式运行

## 适用场景

- 阻止编码 agent 验证或批准自己的代码修改
- 在 CI 中对 PR 运行护栏检查与证明信封验证
- 多模型订阅下按层级分配不同成本模型的任务

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L34: Coding agents frequently verify their own edits, skip checks under context pressure, or run expensive models on tri
> L97: ## Supported Hosts & Agents
> L116: |Engineering Providers|Solver Mode|Verification Boundary|

## 星数曲线

```mermaid
xychart-beta
    title "Wilson1030/RigLock 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 17 --> 53
    line [20, 50]
```

2026-12-24 20 → 2026-12-25 50（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `8b2621248371` · [字段定义](../../DATASET.md)*
