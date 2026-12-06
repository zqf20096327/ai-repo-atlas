# MaxonT/aisync

⭐ 54 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/MaxonT/aisync) · [官网](https://maxont.github.io/aisync/) · 个人维护 · 中文 README

**多 AI 编码代理的共享上下文、文件声明与日志审计中心**

面向同时运行多个 AI 编码代理的开发者的本地中心（~/.ai-sync/，git 仓库）：三方同步共享规则并分层按需注入上下文；通过协作式文件声明（claim/release）检测重叠并返回退出码 3；以哈希链事件日志记录活动，aisync verify 可校验篡改。通过 Claude Code/Codex/Cursor 原生 hooks、MCP server、CLI 与共享指令文件四种方式接入任意代理。需 Python 3.11+ 与 git，仅用标准库实现，MCP SDK 为可选依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 共享规则三方同步与分层加载（作者自测 20,673→7,876 常载 tokens）
- 协作式文件声明与重叠检测（exit 3），非 OS 级锁
- 哈希链日志与 verify 命令提供防篡改校验
- hooks/MCP/CLI/共享指令文件四种接入方式，agent-agnostic

## 适用场景

- 多个 AI 编码代理并发修改同一仓库时避免文件冲突
- 跨仓库共享和同步各工具的规则文件
- 审计代理会话历史并检测日志篡改
- 压缩多代理会话始终加载的规则上下文

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L41: Developers running **two or more AI coding agents** across one or multiple repositories—especially when agents work
> L7: aisync is **agent-agnostic at its core**. It provides native hooks for Claude Code, Codex and Cursor, and exposes it

## 星数曲线

```mermaid
xychart-beta
    title "MaxonT/aisync 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 0 --> 59
    line [3, 26, 34, 38, 42, 45, 47, 48, 49, 50, 53, 54, 54]
```

2026-11-02 3 → 2026-12-06 54（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `75f0e0b6f92d` · [字段定义](../../DATASET.md)*
