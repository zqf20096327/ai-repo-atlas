# ilovepixelart/pi-code

⭐ 47 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/ilovepixelart/pi-code) · [官网](https://npmjs.com/package/pi-code) · 个人维护

**为 pi 编码 agent 提供 Claude Code 配置与功能的扩展包**

面向 pi 编码 agent 的扩展包：读取项目已有的 .claude/ 配置（规则、命令、技能、hooks、output styles、MCP 服务器、agents）并将其在 pi 中加载，同时补齐 pi 缺失的 Claude Code 功能，如 todo、checkpoints、持久记忆、网页搜索、subagents 与 goal。通过一条 pi install 命令安装，每个功能对应 extensions/ 下的一个扩展；对仓库自带配置采用需用户批准的信任机制，headless 运行时未批准的项目一律不加载。要求 pi >=0.80.5 与 Node >=22.19。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取已有 .claude/ 配置并映射到 pi 的生命周期与命令体系
- 提供 todo、checkpoints、记忆、WebSearch/WebFetch、subagents、goal 等扩展功能
- 项目级 MCP/hooks/agents 采用显式批准的加载机制
- 支持 npm、git、本地检出三种安装来源与 /reload 热更新

## 适用场景

- 已有 Claude Code 配置的项目迁移到 pi agent 时复用配置
- 为 pi 编码会话添加待办、检查点与持久记忆
- 在编码 agent 中接入 MCP 服务器与自定义 subagents

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: Claude Code experience for the pi coding agent, in one package. Point pi at a project that already has a `.claude/`
> L38: One `pi install` and everything below loads on the next start. `pi list` shows what is installed, `pi config` toggl
> L44: - **Hooks**: your `.claude/settings.json` hooks on every lifecycle event, with Claude's tool vocabulary, decision f

## 星数曲线

```mermaid
xychart-beta
    title "ilovepixelart/pi-code 星数(近 16 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 35 --> 48
    line [36, 38, 37, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 47]
```

2026-11-13 36 → 2026-12-12 47（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `e7da4c5bdf56` · [字段定义](../../DATASET.md)*
