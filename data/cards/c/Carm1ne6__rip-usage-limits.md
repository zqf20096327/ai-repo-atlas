# Carm1ne6/rip-usage-limits

⭐ 116 · Shell · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Carm1ne6/rip-usage-limits) · [官网](https://nolimitai.app) · 个人维护

**用量打满时把编码 Agent 切到本地无审查模型继续干活**

一个安装脚本与提示词集合：为 Claude Code、Codex、Antigravity、Grok Bot 配置用量耗尽后的接续机制。核心是一个 RELAY.md 接力文件，每步记录目标、已完成事项与下一步；触发用量上限时通过 Claude Code 的 StopFailure hook 或手动命令切换到本机 Ollama 运行的 abliterated 无审查模型继续任务，限额重置后切回云端。安装器按 GPU 显存自动选模型，本地窗口精简工具集并有 .rip/local.json 守卫拦截危险 git 命令与删除操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RELAY.md 接力文件承载任务状态，支持云/本地来回切换
- 按 GPU 显存自动选模型（4B 到 36GB 的 Qwen abliterated 系列）
- Claude Code 通过 StopFailure hook 自动开新窗口切换
- .rip/local.json 守卫阻止本地模型 commit/push/rm -rf 等风险操作

## 适用场景

- 编码配额用尽后让任务在本地模型上继续跑完
- 云/本地模型混跑：批量修改、测试、文档交给本地
- 不想让代码离开本机时用本地模型处理敏感任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: **RIP USAGE LIMITS** puts an uncensored model on your computer behind the agents you already use. One file, the bat
> L84: |**Claude Code**|"You've hit your session limit"|**Automatic.** Its `StopFailure` hook (matcher `rate_limit`) opens

## 星数曲线

```mermaid
xychart-beta
    title "Carm1ne6/rip-usage-limits 星数(近 14 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 31 --> 123
    line [38, 93, 97, 102, 105, 108, 111, 112, 113, 112, 113, 115, 116, 116]
```

2026-12-12 38 → 2027-01-01 116（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `26792e206474` · [字段定义](../../DATASET.md)*
