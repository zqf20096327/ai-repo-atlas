# sehoon787/my-claude

⭐ 17 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/sehoon787/my-claude) · [官网](https://sehoon787.github.io/my-claude/) · 个人维护

**为 Claude Code 用户提供一体化 agent 编排插件**

面向 Claude Code 的插件型 agent 编排层：内置 Boss 元编排器，运行时自动发现 32 个 agent、139 个 skill、MCP 工具与 hooks，按意图分类与 P0–P4 优先级链把任务路由给对应专家，并在完成后独立读取改动文件、运行测试与构建做校验。组件来自 15 个上游开源项目，经 git submodule 固定 SHA 或版本锁定的 CLI/托管 MCP 接入。默认安装刻意精简，可选 web 等技能车道；提供 shell 脚本与 Claude Code 插件两条安装路径。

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

- Boss 元编排器：发现→意图分类→能力匹配→委托→验证五阶段流程
- P0–P4 优先级路由与按复杂度的模型路由表
- 集成 Serena、Headroom、codeburn、context7、exa 等 MCP 服务
- 默认精简安装，可选 web/full-skills 技能车道并可持久化选择

## 适用场景

- 让多个专家 agent 分工完成重构、测试与代码审查
- 在 Claude Code 中按任务复杂度自动路由到合适模型
- 本地跟踪 agent 会话的 token 与成本开销

## 场景标签

`多智能体` `代码审查` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16: **All-in-one agent harness for Claude Code.**
> L20: then routes your task to the right specialist. No config files. No boilerplate.

## 星数曲线

```mermaid
xychart-beta
    title "sehoon787/my-claude 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-28 17 → 2026-12-27 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `6a9086cda40a` · [字段定义](../../DATASET.md)*
