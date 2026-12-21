# Assassin-1234/Friday

⭐ 10 · Python · MIT · 推送 2026-05-12 · [GitHub](https://github.com/Assassin-1234/Friday) · 个人维护

**面向 solo founder 的语音控制自主 AI 工作流系统**

Friday 是一个围绕个人工作流构建的自主 AI 系统，以 Python/FastAPI 后端加 React 仪表盘交付。功能覆盖：Porcupine 唤醒词语音交互、每 5 秒的屏幕感知与视觉分析、双 SQLite 记忆系统（FACTS+WARM）、OpenCode 代码生成管线（writer≠reviewer 审查、最多 2 次重试）、50+ 设备/服务器语音控制、口述转录、定时器提醒、每 60 秒服务器健康监控、按 provider 的预算跟踪与影子模型 A/B 验证，以及每周六自动执行的自我改进任务集。正则意图分类器使 60-70% 命令不经 LLM。面向独立创始人（自述 ADHD 场景）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 正则意图分类使 60-70% 语音命令零 token 消耗
- OpenCode 生成管线：生成→跨模型家族审查→合规审计，writer≠reviewer
- 双 SQLite 记忆系统，核心操作无向量库依赖
- 影子验证并行 A/B 新模型，统计达标后自动晋升

## 适用场景

- 语音控制电脑与远程服务器，免去终端操作
- 跟踪个人专注状态，减少多任务切换损耗
- 按预算上限管理多个 AI provider 的 token 开销
- 让系统每周自动复盘并优化模型路由与记忆

## 场景标签

`模型网关` `工作流自动化` `代码生成` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Your real-life F.R.I.D.A.Y. — an autonomous AI operating system for solo founders.
> L18: Friday is not a chatbot with a microphone. It's an operating system that wraps around your entire workflow — percei

## 星数曲线

```mermaid
xychart-beta
    title "Assassin-1234/Friday 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-21"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-19 10 → 2026-12-21 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `42891125eca5` · [字段定义](../../DATASET.md)*
