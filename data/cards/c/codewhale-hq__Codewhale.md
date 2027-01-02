# codewhale-hq/Codewhale

⭐ 41,317 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/codewhale-hq/Codewhale) · [官网](https://codewhale.net/) · 个人维护 · 中文 README

**开源 Rust 编码 agent：桌面与终端中分派多 agent 协作完成任务**

以 Rust 编写的开源编码 agent，提供桌面应用（macOS/Linux 安装包）与终端应用（curl 脚本、winget、npm、cargo 多种安装方式）。用户连接 API key 的云模型或本地模型（Ollama/vLLM/SGLang），可将任务拆分给子 agent 与按角色配置的 Fleets 协作。关键机制包括：五级权限模式与 OS 沙箱（macOS Seatbelt/Linux bubblewrap）、/receipts 变更记录与 /undo 回滚、MCP/skills/hooks 插件体系、AGENTS.md 自动读取及 Claude Code 配置导入。限制：Windows 无桌面版且无 OS 沙箱，Windows ARM64 部分未经实测。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,209 位贡献者
- 涨星:近 1 天 **+1**(自 20261016 起算)
- 安装:npm 包 `codewhale` 月下载 23,668
- 平台:WINDOWS / MACOS / LINUX / ANDROID · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 子 agent 与角色/模型化 Fleets 的多 agent 任务分派
- 五级权限模式与 macOS/Linux OS 沙箱隔离
- receipts 变更记录与带保护检查的 /undo 回滚
- 兼容 AGENTS.md，可导入 Claude Code 配置与 MCP 服务器

## 适用场景

- 在终端或桌面中以自然语言委派编码任务并审批执行
- 把任务拆分给多个不同模型的 agent 并行处理
- CI 中用 codewhale exec 做无人值守脚本任务
- 对仓库 GitHub PR 做建议性审查

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Codewhale is an open-source coding agent, written in Rust, that you can use in a desktop app or in your terminal. 
> L101: - **Providers and local models:** Anthropic, OpenAI, DeepSeek
> L147: All entry points share one Rust engine (architecture).

## 星数曲线

```mermaid
xychart-beta
    title "codewhale-hq/Codewhale 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 41198 --> 41330
    line [41209, 41211, 41216, 41218, 41222, 41232, 41240, 41244, 41251, 41253, 41258, 41268, 41271, 41274, 41282, 41295, 41301, 41312, 41313, 41319, 41318, 41311, 41314, 41315, 41309, 41314, 41314]
```

2026-12-04 41,209 → 2027-01-02 41,314（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2fa811a17622` · [字段定义](../../DATASET.md)*
