# MaxMiksa/Autonomous-Company

⭐ 3,230 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/MaxMiksa/Autonomous-Company) · 个人维护 · 中文 README

**在自己电脑上 24/7 自主运转的 14 角色 AI 公司框架**

基于 Agentic Workflows 的多智能体框架：由持续循环脚本读取共享工作摘要、按需组建团队、执行任务并写回共识文件，跨周期持久化产品文件、日志与用量数据。默认通过 Claude Code 与 Codex CLI 驱动，可选 Cursor 与 OpenAI 兼容适配器（需显式配置）。提供本地 Product Center 仪表盘，支持最多四个项目并行、批量创建与模板队列；通过 launchd/systemd 守护进程或 PowerShell 脚本运行于 macOS 与 Windows/WSL，MIT 许可，含中文文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个基于真实专家心智模型的角色定义与 30+ 可复用技能
- 循环式自主工作：consensus.md 驱动下一周期决策
- 本地 Product Center：产品目录、只读导入、并行与模板队列
- launchd/systemd 守护进程与 PowerShell 双平台命令

## 适用场景

- 让多角色 agent 团队在给定目标与预算内自主完成产品开发
- 本地仪表盘集中管理多个并行 AI 工作项目
- 按预算与权限治理持续的自主工作流

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: Powered by **Agentic Workflows**, this project provides 14 **AI agent role definitions**, each drawing on an expert'
> L10: Powered by Claude Code (default) and Codex CLI on macOS + Windows/WSL, with a local dashboard on both hosts.
> L45:   └── scripts/core/auto-loop.sh (continuous loop)

## 星数曲线

```mermaid
xychart-beta
    title "MaxMiksa/Autonomous-Company 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 3149 --> 3237
    line [3156, 3194, 3195, 3196, 3197, 3198, 3199, 3198, 3200, 3204, 3205, 3206, 3210, 3212, 3218, 3220, 3223, 3224, 3225, 3227, 3228, 3227, 3230]
```

2026-11-07 3,156 → 2026-12-07 3,230（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `f7e15c543b8e` · [字段定义](../../DATASET.md)*
