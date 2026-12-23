# yvgude/lean-ctx

⭐ 3,996 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/yvgude/lean-ctx) · [官网](https://leanctx.com) · 组织维护

**面向 AI 编码工具的上下文网关：选取相关上下文并留证据**

LeanCTX 定位为 AI 系统的 Context Gateway，介于 AI 工具与其读取的信息之间，核心能力分四块：Select（16 种文件读模式、85+ shell 输出压缩、Tree-sitter AST 27 语言）、Control（PathJail 路径权限、内容过滤器、上下文预算）、Learn（会话记忆、知识图谱、属性图）、Prove（inspect 命令、审计导出、ctx_proof）。通过 CLI、MCP、hooks 与代理路径本地运行，配合 Claude Code、Cursor、Codex 等编码工具使用；宿主保留模型调用权。成本对比的 Shadow Mode 为模拟基线而非实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 种文件读模式与 density 预算压缩，缓存重读返回引用
- PathJail 路径权限与内容过滤、上下文预算控制
- 会话记忆、时序知识图谱与多边属性图（imports/calls/exports）
- ctx_proof/ctx_verify 可导出审计轨迹与本地用量账本

## 适用场景

- 为 Claude Code/Cursor 等工具压缩文件读取与命令输出
- 约束 agent 的文件访问范围并过滤交付内容
- 跨会话保留任务、决策记录并做影响分析
- 审计上下文操作并导出证据供复核

## 场景标签

`编码 Agent` `知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: LeanCTX sits between AI tools and the information they read. It selects
> L26: The open-source **LeanCTX | OSS** runs locally through CLI, MCP, hooks and proxy paths.
> L62: For coding workflows, start with **Claude Code, Cursor or Codex**.

## 星数曲线

```mermaid
xychart-beta
    title "yvgude/lean-ctx 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3954 --> 3999
    line [3957, 3961, 3964, 3963, 3964, 3962, 3967, 3968, 3970, 3972, 3973, 3971, 3974, 3982, 3984, 3985, 3987, 3988, 3991, 3992, 3993, 3992, 3994, 3995, 3996]
```

2026-11-24 3,957 → 2026-12-23 3,996（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `86327c4c5967` · [字段定义](../../DATASET.md)*
