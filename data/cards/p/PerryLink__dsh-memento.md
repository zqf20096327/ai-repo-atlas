# PerryLink/dsh-memento

⭐ 149 · JavaScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/PerryLink/dsh-memento) · [官网](https://www.npmjs.com/package/dsh-memento) · 组织维护 · 中文 README

**给 DeepSeek Harness 加审批门控、可审计的跨会话本地记忆**

一个面向 DeepSeek Harness 的社区插件（npm 包），通过 `ctx.memory` 能力接缝与本地 SQLite（node:sqlite、WAL、0600）提供跨会话记忆：user/agent 两轨 × 两层级 × 按 agentPreset 隔离，每轨每层设硬字符预算；所有写入经服务内审批门（ask/auto/off）并记入审计表；下次会话注入冻结快照。内置 memory/memory_recall 工具、/memory 命令、只读 Web 抽屉与默认只读的 stdio MCP 服务器。约束：依赖 DSH 0.4.0-rc 线与特定 Node 版本，默认无 FTS5 而用子串匹配。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 所有写路径强制经服务内审批门，被拒写入同样记入审计表
- 本地 SQLite 存储，核心零网络、零凭据、零遥测、无原生编译
- 两轨 × 两层 × 按 agentPreset 隔离的硬字符预算，写满返回 BUDGET_EXCEEDED 不静默截断
- 默认只读 stdio MCP 服务器，可被 Claude Desktop 等外部 MCP 客户端检索

## 适用场景

- 让 agent 在多次会话间保留该记的上下文
- 团队要求每次记忆写入都留审批与审计记录
- 用外部 MCP 客户端只读检索本地 agent 记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的类型安全 `ctx.memory` 能力接缝与本地 SQLite 提供方（`node:sqlite`、WAL、`0600`，默认 `$DSH_HOME/dsh-memento/memory
> L87: - **服务内审批门不可绕过**：所有写路径（`add` / `replace` / `remove` / `seed`）均在 `ctx.memory` 服务内部经过审批 waterfall；`writePolicy`（`ask`
> L193: |Harness|DeepSeek Harness `>=0.4.0-rc.1 <0.5.0-0`（最近核验 `dsh-v0.4.0-rc.1`，2026-12-24；详见 docs/compatibility.md）|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-memento 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 146 --> 150
    line [147, 148, 149, 149]
```

2026-12-02 147 → 2026-12-31 149（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `4695ec3627ea` · [字段定义](../../DATASET.md)*
