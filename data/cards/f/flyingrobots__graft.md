# flyingrobots/graft

⭐ 25 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/flyingrobots/graft) · [官网](https://www.npmjs.com/package/@flyingrobots/graft) · 组织维护

**给编码 agent 提供最小结构化代码视图的上下文治理工具**

Graft 位于 AI 编码代理与文件系统之间，按策略返回最小结构正确视图：小文件返回全文，大文件返回基于 Tree-Sitter AST 的结构大纲（函数签名、类层级、行范围），二进制/密钥/锁文件直接拒绝并附机器可读原因码。工具响应携带字节消耗与策略决策回执，供 agent 自调节和运维审计。提供 CLI、MCP（repo-local stdio 与 daemon 两种运行时）、进程内 API 三种入口，通过 npx 安装运行。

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

- 基于 Tree-Sitter AST 的结构大纲，覆盖 JavaScript/TypeScript/Rust/Python/Go/GraphQL/JSON/TOML/YAML/Markdown 等
- 工具响应携带版本化 _schema 元数据与决策回执（bytes consumed/avoided、session depth）
- WARP 结构化历史层：查询 git 历史中的符号增删改名，不向上下文倾倒源码
- GovernorTracker 会话治理：检测失控工具循环、后期大读取等反模式

## 适用场景

- 让编码 agent 读取大型仓库时不塞满上下文窗口
- 多 agent 共享 daemon 会话时隔离各 agent 的工作图
- 审计 agent 会话的上下文消耗与读取策略决策
- 查询代码库 git 历史中的结构性变更（符号增删改名）

## 场景标签

 · 领域:开发者工具/AI 编码基础设施

## 证据(README 行号)

> L3: A context governor for coding agents. Graft enforces read policy so agents consume the smallest structurally correct
> L52: Graft exposes capabilities through three official product entry points: CLI, MCP, and API. MCP has two runtimes: re

## 星数曲线

```mermaid
xychart-beta
    title "flyingrobots/graft 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-20"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-19 25 → 2026-12-20 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2ed3b03015a7` · [字段定义](../../DATASET.md)*
