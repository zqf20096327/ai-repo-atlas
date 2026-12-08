# winfunc/opcode

⭐ 22,487 · TypeScript · AGPL-3.0 · 推送 2026-11-06 · [GitHub](https://github.com/winfunc/opcode) · [官网](https://opcode.sh) · 个人维护

**给 Claude Code 用户的桌面 GUI：管理会话、自建 agent 与用量**

基于 Tauri 2 的桌面应用，为 Claude Code CLI 提供图形界面：浏览 ~/.claude/projects 下的项目与会话并恢复历史、创建带自定义系统提示词与权限的 CC Agents 并在独立进程后台运行、集中管理 MCP 服务器、会话检查点时间线与回滚、CLAUDE.md 内置编辑器、用量与成本仪表盘。数据本地存储，无遥测；依赖 Claude Code CLI 在 PATH 中可用；AGPL 许可。README 说明发布版可执行文件尚未提供，需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 29.7 天,年发版 0,14 位贡献者
- 涨星:近 1 天 **-6**(自 20261016 起算)
- 平台:— · 协议:MCP

## 能力要点

- 可视化浏览与恢复 ~/.claude/projects 会话历史
- 自定义 CC Agents：系统提示词、权限配置、独立进程后台执行
- MCP 服务器集中管理，支持从 Claude Desktop 导入配置
- 会话检查点时间线、分支回滚与 diff 查看

## 适用场景

- 用图形界面管理多个 Claude Code 项目与历史会话
- 为不同任务创建可复用的专用编码 agent
- 按模型/项目/日期追踪 Claude API 用量与成本
- 统一管理 MCP 服务器配置并测试连接

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: **opcode** is a powerful desktop application that transforms how you interact with Claude Code. Built with Tauri 2,
> L44: - **Custom AI Agents**: Create specialized agents with custom system prompts and behaviors
> L127: - **Claude Code CLI**: Install from Claude's official site

## 星数曲线

```mermaid
xychart-beta
    title "winfunc/opcode 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 22426 --> 22492
    line [22431, 22433, 22437, 22438, 22447, 22449, 22451, 22452, 22454, 22451, 22453, 22454, 22458, 22462, 22464, 22467, 22465, 22464, 22474, 22477, 22484, 22485, 22487, 22486, 22487, 22487]
```

2026-11-08 22,431 → 2026-12-08 22,487（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-18 · 置信度 high · 依据 README sha `8e9a4684b411` · [字段定义](../../DATASET.md)*
