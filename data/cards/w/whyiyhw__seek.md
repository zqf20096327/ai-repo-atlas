# whyiyhw/seek

⭐ 24 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/whyiyhw/seek) · [官网](https://seek.whyiyhw.com) · 个人维护 · 中文 README

**面向开发者的本地 coding-agent 引擎：脚本/编辑器驱动，单二进制**

一个无头 coding-agent 引擎，以单个 Go 静态二进制分发（约 6 MB），可通过 JSONL 事件流（CI/脚本）或 ACP 协议（Zed 等编辑器与 dispatcher）驱动，在本地仓库中读改文件、运行受限命令。内置 plan mode、子 agent、定时任务（cron）、memory、MCP、checkpoints/undo 与代码审查；默认接入 DeepSeek 并围绕其 prompt 缓存优化成本，也支持 OpenAI、Gemini、GLM 等。Windows 无沙箱，Anthropic 模型暂不可用工具调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制、无守护进程，JSONL/ACP 两种驱动方式，事件类型为稳定契约
- 权限分级：plan mode 只读、默认拒绝 shell/越界文件/--yolo 全放行，并内置可选沙箱（macOS Seatbelt、Linux Landlock）
- 围绕 DeepSeek 缓存定价设计，实测 95–97% 缓存命中率
- goal run/autopilot（并行 git worktree）/cron/judge rubric 评分等长任务机制

## 适用场景

- 在 CI 中让 agent 自动修复失败的测试并以 JSONL 事件回读结果
- 在 Zed 等编辑器里接入本地 coding agent
- 拆分长目标为并行任务并在本地 worktree 提交
- 按 rubric 批量评分 JSONL 输出并控制成本上限

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  A headless coding agent engine. Start it from a script, a CI job, an editor or a dispatcher. It works in your repo 
> L13: There are two ways to drive it:

## 星数曲线

```mermaid
xychart-beta
    title "whyiyhw/seek 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-28 24 → 2026-12-27 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `ada8ace9f1f6` · [字段定义](../../DATASET.md)*
