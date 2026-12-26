# niuwoai/willdeep-cli

⭐ 251 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/niuwoai/willdeep-cli) · [官网](https://willdeep.com) · 个人维护 · 中文 README

**自托管 AI 编码 Agent 运行时，终端/浏览器/手机三端共用会话**

以 Rust 实现的常驻 Runtime Daemon 承载长时间编码任务：TUI、Web 客户端与手机中继共享同一会话、审批与任务状态，客户端断开后 Runtime 可继续执行。支持通过 @ 菜单把任务委派给 Codex、Claude Code 等 CLI 并以退出码裁决子 Agent 结果；提供每行改动归因、审批/工具调用审计记录、检查点回退与跨重启的目标 token 预算，浏览器自动化为受限无头 CDP 路径。面向在私有机器上单人可信操作的运维者，Web 模式不含应用级多用户认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 常驻 Runtime Daemon：会话持久化、恢复与结构化事件
- 委派外部 CLI（Codex/Claude Code/AGY），失败时报告而不切换内置工具
- 每行改动可归因到具体 Agent 与工具调用，附审批与验证审计记录
- Skills、MCP、插件、多工作区与隔离子 Agent worktree

## 适用场景

- 在终端发起任务、手机审批、浏览器里复查结果
- 把回归审查或链接修复等任务委派给指定编码 CLI
- 要求编码过程留下可审计的改动与验证证据

## 场景标签

`编码 Agent` `多智能体` `浏览器自动化` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L13: WillDeep runs long-lived coding tasks on a local Runtime. The TUI, Web client and phone relay share the same sessio
> L17: ### Delegate tasks to Codex, Claude Code or AGY
> L126: - Rust Runtime Daemon with durable sessions, recovery and structured events

## 星数曲线

```mermaid
xychart-beta
    title "niuwoai/willdeep-cli 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 250 --> 254
    line [253, 252, 253, 251, 251]
```

2026-11-27 253 → 2026-12-26 251（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `376a0f9cf0f5` · [字段定义](../../DATASET.md)*
