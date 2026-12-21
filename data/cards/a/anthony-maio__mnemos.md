# anthony-maio/mnemos

⭐ 33 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/anthony-maio/mnemos) · [官网](https://mnemos.making-minds.ai) · 个人维护

**给编码 agent 提供本地分区记忆的存储层**

Mnemos 是面向 coding agent 的 local-first 记忆层，将项目、工作区与全局上下文分 scope 存储于本地 SQLite，重启后可经 CLI 或 MCP 读取同一记录。0.7.0 版本提供显式事实存储、来源溯源、遗忘抑制与批量召回，通过 MCP 兼容 Claude Code、Claude Desktop、Cursor 与 Codex 等宿主。内置 UI 引导宿主配置与健康检查。五个仿生记忆模块（surprisal、mutable_rag、affective、sleep、spreading）默认关闭，需显式 opt-in，作者声明尚无 held-out 基准证明其质量优势。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 项目/工作区/全局三档 scope 的本地 SQLite 持久化记忆
- MCP 兼容 Claude Code、Claude Desktop、Cursor、Codex 等宿主
- 记忆可检查：mnemos inspect 可解释某条记忆与任务的相关性
- 五个仿生实验模块默认关闭，显式 opt-in

## 适用场景

- 让 Claude Code / Codex 跨会话记住仓库约定与修复经验
- 需要记忆来源可检查、scope 不互相污染的多项目工作流
- 在本地离线环境运行 agent 记忆服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: Mnemos is a local-first memory layer for coding agents. The v1 target is straightforward:
> L25: - MCP compatibility for Claude Code, Claude Desktop, generic MCP hosts, and documented Codex setup

## 星数曲线

```mermaid
xychart-beta
    title "anthony-maio/mnemos 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-30", "2026-12-04", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21"]
    y-axis "stars" 27 --> 34
    line [28, 29, 30, 31, 32, 33, 33]
```

2026-11-22 28 → 2026-12-21 33（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0cc25c54de47` · [字段定义](../../DATASET.md)*
