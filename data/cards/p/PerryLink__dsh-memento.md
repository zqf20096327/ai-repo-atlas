# PerryLink/dsh-memento

⭐ 147 · JavaScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/PerryLink/dsh-memento) · [官网](https://www.npmjs.com/package/dsh-memento) · 个人维护 · 中文 README

**DeepSeek Harness 插件：跨会话记忆带审批门与审计**

为 DeepSeek Harness 提供类型安全的 ctx.memory 能力接缝的社区插件：内置零依赖本地 SQLite 存储与 memory 工具，会话开始时向系统提示注入冻结快照。写入按 user/agent 轨道 × workspace/user-global 层组织，每轨每层有硬字符预算，所有写入经服务内部审批门（writePolicy ask/auto/off）并生成可重建的审计链。支持 /memory 命令、只读 Web 面板、只读 stdio MCP 服务器、JSON 后端与 dsh-memory-protocol v1 适配器（mem0、Hermes、CLAUDE.md 格式导入）。通过 dsh plugin 命令安装，无构建步骤。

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

- 写入强制经服务内部审批门，审批对可重建审计链
- 两条轨道 × 两层级 × 按 agentPreset 隔离，硬字符预算
- 附带默认只读的 stdio MCP 服务器与 Web 记忆面板
- 支持 JSON 后端与 mem0/Hermes/CLAUDE.md 格式适配器导入导出

## 适用场景

- 让 agent 在多轮会话间记住用户偏好与环境约定
- 要求每次记忆写入经人工审批并留审计记录的场景
- 通过 MCP 客户端只读检索既有记忆库
- 从 mem0 或 CLAUDE.md 等格式迁移已有记忆数据

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: **让模型跨会话记住该记的事，同时每一次写入都过审批门、留审计痕。**
> L51: 写下一条值得记住的事，它就在下一次会话开头等着模型——而那次写入过了审批门、留了审计行。、`dsh-memento` 给 DeepSeek Harness 补的是**能力接缝**，不是又一个记忆仓库：一个类型安全的 `ctx.me
> L55: **四项性质，一条接缝**：有界（每轨/每层硬性字符预算）、可审计（审批对 + 插件审计表）、可移植（`/memory export` / `import`、JSON 后端与协议适配器注册表）、需权限（写入经服务内审批门；零网络、

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-memento 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-21"]
    y-axis "stars" 145 --> 148
    line [146, 147, 147]
```

2026-11-22 146 → 2026-12-21 147（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f5b68f0b3e3c` · [字段定义](../../DATASET.md)*
