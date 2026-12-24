# flyingrobots/graft

⭐ 25 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/flyingrobots/graft) · [官网](https://www.npmjs.com/package/@flyingrobots/graft) · 组织维护

**给编程 agent 的上下文治理器：按结构化视图供给代码**

Graft 位于 agent 与代码仓库之间，执行读取策略：小文件返回全文，大文件返回 Tree-Sitter AST 摘要加跳转表，对机密、二进制、锁文件与构建产物直接拒绝；每次响应附带计量回执。它将符号、引用与提交历史索引进隔离的 sidecar 图，提供符号级 blame、churn、死代码检测与 PR 审查。以 MCP 服务器、CLI/git 子命令、TypeScript 库三种形态提供，支持 TS/JS、Python、Rust、Go 等语言，面向使用 AI 编程 agent 的开发者。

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

- 治理式读取：按阈值返回 AST outline 并附字节计量回执
- 机密/锁文件/构建产物硬拒读与读取预算、会话深度上限
- sidecar 图存储符号级历史，支持 blame/churn/死符号/PR 审查
- 三种入口：MCP 服务器（含多仓库 daemon）、CLI、TypeScript 库

## 适用场景

- 限制 coding agent 的上下文消耗，避免整文件倾倒
- 对 PR 做符号级结构与破坏性变更审查
- 多仓库/多 worktree 环境下共享常驻索引服务

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **A context governor for coding agents.** Graft enforces read policy so agents consume the smallest structurally cor
> L16: 4. **Three Native Surfaces** — Use Graft as an **MCP server** (repo-local or shared multi-repo daemon), a **CLI / `

## 星数曲线

```mermaid
xychart-beta
    title "flyingrobots/graft 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-24"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-19 25 → 2026-12-24 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `bdbd74d42d9e` · [字段定义](../../DATASET.md)*
