# witg-labs/little-brother

⭐ 4 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/witg-labs/little-brother) · 组织维护

**个人 AI 操作系统模板：让 AI 助手持久记忆并自查工作**

由纯 Markdown 文件构成的模板系统，将既有 AI 助手转变为持久化个人 agent：用户信息与偏好存放在用户自有文件中，通过访谈流程生成记忆文件；任务过大时以书面简报委托 builder AI，并在回报前对照源内容核验结果；检查与定时任务在后台按计划运行。仓库提供 setup、memory、rules、skills、handoff、tools 等分层目录，附核验脚本 verify_branch.sh 与 memory_lint.py；支持 Claude、ChatGPT、Gemini、Perplexity、Grok 或本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 访谈式生成记忆文件，每次修改需用户批准
- builder 委托机制：书面简报 + 完成契约 + 分支核验
- memory_lint.py 控制记忆文件体积并扫描敏感信息
- 可运行于任意聊天 AI，工具型 agent 可解锁后台检查与定时任务

## 适用场景

- 让个人 AI 助手记住工作习惯，无需重复说明
- 把大型任务委托给 builder AI 并核验交付质量
- 按计划在后台运行检查与提醒任务

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **In one sentence:** Little Brother is a set of plain-text files that turns an AI assistant into a personal agent th
> L9: You give short directions. Your agent keeps everything it learns about you in files you own, so you never explain th

## 星数曲线

```mermaid
xychart-beta
    title "witg-labs/little-brother 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-19 3 → 2026-12-30 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `1fdf3f9daf76` · [字段定义](../../DATASET.md)*
