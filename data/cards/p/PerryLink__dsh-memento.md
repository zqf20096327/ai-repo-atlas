# PerryLink/dsh-memento

⭐ 147 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-memento) · [官网](https://www.npmjs.com/package/dsh-memento) · 组织维护 · 中文 README

**DeepSeek Harness 插件：跨会话本地记忆库，写入过审批留审计**

面向 DeepSeek Harness 的社区插件，提供类型安全的 ctx.memory 能力接缝与本地 SQLite 存储实现：user/agent 两轨 × 两层级 × 按 agentPreset 隔离，每轨每层设硬字符预算。所有写入经服务内审批门（ask/auto/off）并记录审计；下次会话注入冻结快照。附带 memory/memory_recall 工具、/memory 命令、只读 Web 面板与 stdio MCP 服务器（默认只读）。核心零网络零凭据，依赖 node:sqlite，无原生编译。需 DSH 0.2.x–0.3.x 与指定 Node 版本。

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

- 写入全部经服务内审批门，被拒写入同样记入审计表
- 两轨×两层硬字符预算，写满返回结构化错误不截断
- 冻结快照注入 system/message，附 [source]/[scope] 来源标签
- 内置 mem0、hermes、Claude Code 三种纯数据适配器

## 适用场景

- 让 DSH 中的 agent 跨会话记住用户偏好与任务上下文
- 团队要求记忆写入必须人工审批并留痕的场景
- 通过 MCP 客户端只读检索本地记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的类型安全 `ctx.memory` 能力接缝与本地 SQLite 提供方（`node:sqlite`、WAL、`0600`，默认 `$DSH_HOME/dsh-memento/memory
> L29: `dsh-memento` 为 DeepSeek Harness 提供**有界、可审计、可移植、需权限**的本地记忆能力接缝：`user` / `agent` 两条轨道 × `user-global` / `workspace` 

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-memento 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-22"]
    y-axis "stars" 145 --> 148
    line [146, 147, 147]
```

2026-11-23 146 → 2026-12-22 147（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4920637495f9` · [字段定义](../../DATASET.md)*
