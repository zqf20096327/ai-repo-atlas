# matthewyjiang/rho

⭐ 19 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/matthewyjiang/rho) · [官网](https://matthewyjiang.github.io/rho/) · 个人维护

**在自有机器上用任意模型运行编码 agent 的 Rust 工具**

用 Rust 编写的编码 agent 编排工具：在用户自己的机器上运行 agent 会话，支持终端 TUI、桌面应用 Rho UI 和 Discord 机器人三种入口。会话可在退出终端后于后台继续，`rho --resume` 恢复；可互联多台机器，让笔记本上的 agent 在工作站上开启会话。按模型拆分子 agent 并行分工，通过 MCP、OpenAPI、插件、技能、触发器、钩子与工作流扩展，并以 Rust SDK 供自行构建 agent。默认无需确认即运行命令和编辑文件，可通过权限模式调整。提供 macOS/Linux/Windows 安装脚本与 Scoop、dnf、Cargo 安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话后台运行，`rho --resume` 恢复继续
- 互联多台机器，跨设备开启 agent 会话
- 支持多 provider 接入及按模型拆分子 agent（含 Claude Code）
- MCP/OpenAPI/插件/技能/触发器/钩子/工作流扩展与 Rust SDK

## 适用场景

- 在终端或桌面窗口中运行编码 agent 并随时退出再恢复
- 让笔记本上的 agent 调度工作站上的会话
- 给 Discord 服务器加机器人回答项目相关问题
- 用不同模型的子 agent 分担编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Rho runs coding agents on your own machines, with the model you choose. It's written in Rust and it's lightning fast
> L17: - Split work between subagents on different models, including Claude Code.

## 星数曲线

```mermaid
xychart-beta
    title "matthewyjiang/rho 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 15 --> 20
    line [17, 16, 17, 18, 19, 19]
```

2026-12-03 17 → 2027-01-01 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a20549998e8d` · [字段定义](../../DATASET.md)*
