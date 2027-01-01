# yonatangross/orchestkit

⭐ 331 · Shell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yonatangross/orchestkit) · [官网](https://orchestkit.dev) · 个人维护

**为 Claude Code 等编码 agent 提供技能、agent 与 hook 的插件集**

OrchestKit 以 Claude Code 插件形式分发 35 个技能、30 个专用 agent（如 backend-architect、security-auditor）与 10 个 hook，为编码会话提供生产模式知识、任务路由与防护（秘密泄露、破坏性命令、输出脱敏）。同一插件面向 Cursor、Codex、Devin、OpenCode、Pi、Antigravity 等宿主打包，并给出各宿主按实测记录的支持矩阵。数据仅写入本地文件，shipped hook 不发起网络调用。Context7 为 25 个 agent 的前置依赖但由用户自行配置。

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

- 35 个技能、30 个 agent、10 个 hook 的单插件分发（MIT 许可，无账号）
- 8 个编码宿主的支持矩阵，标注各宿主可用的技能/agent/hook 数量
- 10 个 hook：秘密防护、破坏性命令拦截、输出脱敏、会话交接
- hooks 仅写本地文件，无网络调用、无模型调用、无遥测

## 适用场景

- 在多个编码 agent 之间复用同一套技能与工作流
- 为 Claude Code 会话添加秘密泄露与破坏性命令防护
- 让 agent 持久记住团队的代码模式与偏好

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: OrchestKit is free and open source (MIT, no account): skills and agents for Claude Code, Cursor, Codex and five mor
> L110: |** 35 Skills**|Workflows, FastAPI, React 19, testing, security, database design. Each session carries the names a
> L112: |** 10 Hooks**|Harm prevention only: secrets, destructive commands, fetched code, output redaction. No nudges, no 

## 星数曲线

```mermaid
xychart-beta
    title "yonatangross/orchestkit 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 312 --> 332
    line [313, 315, 317, 318, 319, 320, 321, 322, 323, 324, 325, 327, 329, 331, 331]
```

2026-12-03 313 → 2027-01-01 331（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `bd2963590913` · [字段定义](../../DATASET.md)*
