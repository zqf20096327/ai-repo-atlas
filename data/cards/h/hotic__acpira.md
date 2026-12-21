# hotic/acpira

⭐ 29 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/hotic/acpira) · [官网](acpira.com) · 个人维护 · 中文 README

**为 coding agent 提供的本地工作台：统一运行与管理多个 agent**

基于 ACP 协议、Rust 编写的编码 agent 工作台：通过各厂商官方 CLI 运行 Claude Code、Codex、Kimi Code 等外部 agent，保留其自身 harness；对仅有模型 API 的场景提供内置 agent（读文件、改代码、执行命令、联网搜索、规划）。同一引擎支持桌面应用、VS Code/Cursor/IntelliJ 插件及 iOS/Android 配对手机端。提供插件系统（agent 可自写插件、逐版本确认回滚）、@提及跨 agent 委派、SSH 远程与扫码配对。桌面端 macOS/Windows/Linux 提供 Releases 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ACP 连接 Claude Code/Codex 等 CLI，保留各 agent 自身工具与上下文管理
- 内置 agent 支持任意 OpenAI/Anthropic 兼容端点
- 自扩展插件系统：agent 可起草插件，用户确认后即时生效、可回滚
- 桌面/IDE 插件/手机端共用同一引擎，SSH 远程与扫码配对免账号

## 适用场景

- 在同一界面中管理多个编码 agent 的会话与执行记录
- 用手机扫码远程批准/追加电脑上的 agent 任务
- 为只有模型 API 的场景运行内置编码 agent
- 通过插件为 agent 添加工具、hooks 与专属 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: **A native workbench for coding agents.**
> L89: Acpira connects to agent CLIs through ACP and keeps model calls and execution in the selected agent. Claude Code, C
> L125: The **Acpira** agent is built in and needs only a model endpoint and its key; see Built-in agent. Other agents are

## 星数曲线

```mermaid
xychart-beta
    title "hotic/acpira 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-21"]
    y-axis "stars" 18 --> 30
    line [19, 20, 21, 23, 22, 23, 25, 26, 27, 28, 27, 29, 28, 29]
```

2026-11-22 19 → 2026-12-21 29（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `a30b2a0b624e` · [字段定义](../../DATASET.md)*
