# Camil-H/cli-agent-lint

⭐ 59 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Camil-H/cli-agent-lint) · 个人维护

**审计 CLI 工具是否适配 AI Agent 使用的静态检查器**

用 Go 编写的命令行审计工具，对目标 CLI 运行 34 项检查并输出字母分级评分卡。检查分 5 类：流程安全（不阻塞 Agent 循环）、token 效率（JSON 输出、quiet 模式等）、自描述性（--help 可供 Agent 学习）、自动化安全（--yes/--dry-run 等防破坏机制）、输出可预测性（确定性输出、退出码、重试信息）。检查分被动（仅分析 --help）与主动（子进程执行目标 CLI，可用 --no-probe 关闭）两种方式，支持 text/json 输出格式。通过 go install、Homebrew、apt 仓库或二进制分发。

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

- 34 项检查覆盖 5 个类别，输出 A-F 字母分级评分卡
- 检查方法分被动（分析 --help）与主动（子进程探测，可用 --no-probe 禁用）
- 主动模式清理敏感环境变量并施加资源限制，建议审计不可信 CLI 时用 --no-probe 或容器隔离
- 支持 text/json 输出、按类别/检查 ID 跳过、退出码契约（0/1/2）

## 适用场景

- 发布 CLI 前检查其是否适配 AI Agent 非交互调用
- 审计存量 CLI 工具在 Agent 循环中是否阻塞或浪费上下文
- 用 JSON 输出把审计结果接入 CI 流程

## 场景标签

 · 领域:开发者工具/Agent 工具链

## 证据(README 行号)

> L3: Audit CLI tools for AI agent-readiness. Runs 34 checks across 5 categories and produces a letter-grade scorecard tel
> L74: Every check targets a specific property that matters when an AI agent drives a CLI non-interactively. Checks are or

## 星数曲线

```mermaid
xychart-beta
    title "Camil-H/cli-agent-lint 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 57 --> 60
    line [58, 59, 59]
```

2026-11-07 58 → 2026-12-07 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ac3da0da4227` · [字段定义](../../DATASET.md)*
