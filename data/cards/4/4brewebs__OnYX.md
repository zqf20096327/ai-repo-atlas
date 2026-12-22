# 4brewebs/OnYX

⭐ 6 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/4brewebs/OnYX) · [官网](https://4brewebs.github.io/openonyx-web/) · 个人维护

**给编码 agent 使用者的确定性 Rust 微内核与单二进制 harness**

以 Rust workspace 组织的开源项目：onyx-core 提供零依赖的微内核契约、同步有序 tick 与确定性 RNG；onyx-soul 与 onyx-soul-agents 给出默认实现与多 agent harness（快照回溯、子 agent、审批策略、录制/重放）；onyx-scent 提供 tree-sitter 多语言 AST 索引与 @TOON 编码；onyx-workspace 提供 OS 沙箱、权限规则、MCP 客户端、Sprout 服务编排与隔离 worktree。open-onyx 以 CLI/TUI/Web 形式交付，经 cargo install 安装。README 明示处于 v0 阶段，公共契约尚未稳定，可能发生破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 零外部依赖的核心契约 crate（onyx-core/onyx-soul/onyx-soul-agents）
- tick 索引快照与回溯、子 agent 隔离 Git worktree 与三方合并
- 7 语言的确定性 tree-sitter AST 索引与 blake3 增量缓存
- OS 级沙箱（bwrap/sandbox-exec/OCI）与 MCP 客户端支持

## 适用场景

- 在沙箱与权限约束下运行多 agent 编码任务
- 需要录制/重放与时间回溯的 agent 调试流程
- 对代码库做确定性 AST 轮廓与影响分析

## 场景标签

`编码 Agent` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: |`open-onyx`|crates.io|manual|Harness CLI/TUI/Web PWA (`cargo install open-onyx`)|
> L70: - `AgentGraph`, `AgentSnapshotStore` (tick-indexed snapshots & rewind), `AgentBus`, `AgentHost`
> L84: - OS Sandbox & Process Supervision (`sandbox.rs`): `SandboxMode` (`Off`, `WorkspaceWrite`, `StrictContainer`) with 

## 星数曲线

```mermaid
xychart-beta
    title "4brewebs/OnYX 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-13", "2026-12-19", "2026-12-22"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-05 3 → 2026-12-22 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `a97ee2e3dd23` · [字段定义](../../DATASET.md)*
