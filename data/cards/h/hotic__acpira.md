# hotic/acpira

⭐ 33 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/hotic/acpira) · [官网](acpira.com) · 个人维护 · 中文 README

**基于 ACP 的原生编码代理工作台：统一运行多个 agent CLI**

以 Rust 为核心、基于 Agent Client Protocol 构建的编码代理工作台。桌面应用、VS Code/Cursor 扩展、IntelliJ IDEA 插件共享同一引擎与会话数据；通过 ACP 驱动 Claude Code、Codex、Kimi Code 等官方 agent CLI，内置 agent 可接任何 OpenAI 或 Anthropic 兼容端点。支持 @name 跨 agent 委派、热插拔插件（可由 agent 自行起草、逐版确认、可回滚）、SSH 远程文件夹与手机配对遥控。桌面提供 macOS/Windows/Linux 安装包，Linux 为预览版。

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

- 通过 ACP 驱动 Claude Code、Codex、Kimi Code 等 13 种 agent CLI，CLI 由厂商自带 harness 运行
- 内置 agent 接任何 OpenAI 或 Anthropic 兼容端点，覆盖读文件、编辑、运行命令、联网搜索与规划
- 插件为文件夹形式，热插拔、逐版本确认、可回滚，agent 可自行起草插件
- SSH 远程主机文件夹与扫码配对的 iPhone/Android 遥控，无需账号

## 适用场景

- 在一个界面里同时管理 Claude Code、Codex 等多个编码 agent 的会话
- 只有模型 API 时用内置 agent 完成日常读写代码与跑测试
- 通过手机扫码远程审批和操控电脑上运行的 agent 任务
- 用插件机制为团队添加自定义工具、MCP 服务器或专属 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2:  A native workbench for coding agents.
> L9: Acpira is built on ACP with a Rust core. It runs Claude Code and Codex on your own login and their own harness, or i
> L87: Acpira connects to agent CLIs through ACP and keeps model calls and execution in the selected agent. Claude Code, C

## 星数曲线

```mermaid
xychart-beta
    title "hotic/acpira 星数(近 14 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 21 --> 34
    line [22, 23, 25, 26, 27, 28, 27, 29, 28, 29, 31, 32, 33, 33]
```

2026-11-30 22 → 2026-12-29 33（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `f5b7a03d4c34` · [字段定义](../../DATASET.md)*
