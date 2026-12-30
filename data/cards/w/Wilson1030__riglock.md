# Wilson1030/riglock

⭐ 163 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/Wilson1030/riglock) · [官网](https://wilson1030.github.io/riglock/) · 个人维护

**为编码 agent 提供冷启动反自审批与 0-token Git 护栏的 CLI 工具**

面向编码 agent 的本地优先编排与护栏 CLI：将工作按 8 个确定性层级路由到已配置的提供商，强制作者与验证者为不同 dispatch（冷启动验证），并提供零 token 的静态检查与 Git 门禁，默认不强制 Git hook。支持 GitHub Actions 中以 check/ci-verify 两种模式运行，协调者以 HMAC-SHA256 签署 dispatch 元数据，密钥存放于 Git 仓库之外。需要 Python 3.10+ 与 Git，Node.js 18+ 仅为交互式 TUI 的可选依赖；默认零遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冷启动反自审批：强制 author_dispatch_id != verifier_dispatch_id
- 0-token 静态门禁与 ci-verify 证明信封校验，可作为 5 行 GitHub Action
- 8 层确定性任务路由，协调者目标 2–4 轮/任务
- 支持 Claude Code、Codex CLI、Cursor、Grok 等多种宿主 agent

## 适用场景

- 阻止编码 agent 审批自己提交的代码改动
- 在 CI 中校验 PR 的签名验证证据（riglock-proof-v1）
- 多提供商订阅降级时确定性地分配工程任务层级

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L44: Coding agents frequently verify their own edits, skip checks under context pressure, or run expensive models on tri
> L107: ## Supported Hosts & Agents

## 星数曲线

```mermaid
xychart-beta
    title "Wilson1030/riglock 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 71 --> 171
    line [79, 109, 142, 163]
```

2026-12-26 79 → 2026-12-30 163（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `66f91438e8f4` · [字段定义](../../DATASET.md)*
