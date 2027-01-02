# tokensafe-dev/tokensafe

⭐ 49 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/tokensafe-dev/tokensafe) · [官网](https://tokensafe.dev) · 组织维护

**为 AI 编码代理削减上下文消耗并提供运行时验证与评审分流的基础设施**

TokenSafe 是面向 AI 编码代理的本地基础设施平台，含三个共享同一本地引擎与 SQLite 存储的能力：Context 通过 AST 切片（Tree-sitter 覆盖 13 种语言）、BM25 检索、上下文治理与本地代理层削减代理读取量；Sextant 实现 OUMV（观察/理解/变更/验证）协议，附带 18 个适配器（React/Vue、Next.js、FastAPI、Flask、Gin、Express 等）接入运行中的应用；Review Gatekeeper 按 Tier 0/1/2 风险分级决定人工评审范围。通过 MCP 工具、CLI、hooks、GitHub App 等形式提供，观察功能免费，写入路径需 Solo 及以上计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AST 感知代码切片与 BM25 仓库检索（SQLite FTS5 三元组索引）
- Sextant/OUMV 运行时观察-变更-验证，18 个认证栈适配器
- Review Gatekeeper 按 Tier 0/1/2 风险分级路由人工评审，哈希链审计记录
- 本地代理层折叠在途工具结果并治理提示缓存前缀

## 适用场景

- 给 Claude Code/Cursor 等代理接入 MCP 工具减少上下文浪费
- 代理编辑后对运行中的应用做回滚或沙箱验证
- 团队按风险分级只让人工评审高风险变更

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  TokenSafe is an integrated infrastructure platform for AI coding agents. Context cuts what your agent reads. Sextan
> L44: TokenSafe addresses those problems with three capabilities that share one local engine, one installation and one da
> L48: |**Context**|Give the agent the relevant slice of the repository, search results, logs and history — not the whole 

## 星数曲线

```mermaid
xychart-beta
    title "tokensafe-dev/tokensafe 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-18", "2026-12-19", "2027-01-02"]
    y-axis "stars" 46 --> 50
    line [47, 48, 49, 49]
```

2026-12-04 47 → 2027-01-02 49（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `c064a797083c` · [字段定义](../../DATASET.md)*
