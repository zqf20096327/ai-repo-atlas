# 0xmariowu/AgentLint

⭐ 71 · Shell · MIT · 推送 2026-12-06 · [GitHub](https://github.com/0xmariowu/AgentLint) · [官网](https://www.agentlint.app/) · 个人维护 · 中文 README

**面向 AI 编码 Agent 工作流配置的静态检查工具**

一个针对 AI 编码 Agent 运行环境（harness）的 lint 工具，检查对象为 AGENTS.md、CLAUDE.md、CI 配置、hooks 与 .gitignore 等上下文文件。提供 51 项确定性核心检查（覆盖可发现性、指令、可构建性、连续性、安全、harness 六个维度）和 7 项可选扩展检查（需 AI 子代理或本地 Claude Code 会话日志）。通过 npm 全局安装 CLI 后在 git 仓库运行 agentlint check 输出 0-100 评分，另提供在线 Linter、配置转换器与 CLAUDE.md 生成器。MIT 许可。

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

- 51 项确定性核心检查，按 6 维度加权评分
- 7 项可选扩展检查：AI 子代理分析 + 读取本地 Claude Code 会话日志
- 提供在线 Linter、CLAUDE.md ↔ AGENTS.md ↔ .cursorrules 转换器与生成器
- 支持 Claude Code 插件（/al 命令）与 GitHub Action

## 适用场景

- 检查 AGENTS.md/CLAUDE.md 等上下文文件的规则质量与长度限制
- 审查 AI 触发的 CI 与 hooks 的安全配置
- 为团队仓库建立 harness 健康度评分基线

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The linter for your agent harness.
> L19: > AgentLint scores your harness across **51 deterministic checks on 6 core dimensions**, plus **7 opt-in extended c

## 星数曲线

```mermaid
xychart-beta
    title "0xmariowu/AgentLint 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 59 --> 72
    line [60, 63, 64, 65, 66, 67, 68, 69, 70, 71, 71]
```

2026-11-07 60 → 2026-12-07 71（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `9ee81f3b1894` · [字段定义](../../DATASET.md)*
