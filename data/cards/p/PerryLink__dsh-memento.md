# PerryLink/dsh-memento

⭐ 148 · JavaScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/PerryLink/dsh-memento) · [官网](https://www.npmjs.com/package/dsh-memento) · 个人维护 · 中文 README

**给 DeepSeek Harness 加跨会话记忆与审计的插件**

为 DeepSeek Harness 提供有界、分层、审批门控的本地跨会话记忆：`ctx.memory` 能力接缝 + 零依赖 SQLite 存储（node:sqlite、WAL、0600 文件权限），内置 memory / memory_recall 工具、/memory 命令、冻结快照系统提示注入，两轨 × 两层 × 按 agentPreset 隔离并设硬字符预算。所有写入经服务内审批门并留审计表；可选 stdio MCP 服务器默认只读。要求 DSH 特定版本与 Node 24/26，Windows/macOS/Linux 可用，无原生编译。社区插件，与 DeepSeek 官方无关。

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

- 写入强制经审批门（writePolicy ask/auto/off），被拒写入也记入审计表
- 本地 SQLite 存储，核心零网络、零凭据、零遥测
- 两轨 × 两层硬字符预算，写满返回结构化错误不静默截断
- 内置 mem0 / hermes / claude-code 记忆格式适配器与 v1 跨插件协议

## 适用场景

- 让 agent 跨会话保留用户偏好与工作区上下文
- 需要每次记忆写入可审批、可审计的团队场景
- 通过 MCP 只读检索现有记忆库（如 Claude Desktop / Codex）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的类型安全 `ctx.memory` 能力接缝与本地 SQLite 提供方（`node:sqlite`、WAL、`0600`，默认 `$DSH_HOME/dsh-memento/memory
> L31: `dsh-memento` 为 DeepSeek Harness 提供**有界、可审计、可移植、需权限**的本地记忆能力接缝：`user` / `agent` 两条轨道 × `user-global` / `workspace` 
> L182: - **静态体检**：已对照 DSH `0.4.0-alpha.1` 验证，`dsh-plugin-doctor` K10–K13 全部 `pass`。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-memento 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 146 --> 149
    line [147, 148, 148]
```

2026-11-27 147 → 2026-12-26 148（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `63944a69555f` · [字段定义](../../DATASET.md)*
