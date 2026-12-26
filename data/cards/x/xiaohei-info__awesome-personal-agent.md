# xiaohei-info/awesome-personal-agent

⭐ 13 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/xiaohei-info/awesome-personal-agent) · [官网](https://xiaohei-info.github.io/awesome-personal-agent/) · 个人维护 · 中文 README

**自托管的个人 Agent 工作台：跟踪事项、待决问题与权限**

APA（Awesome Personal Agent）是一个自托管的 Go 单二进制工作台，运行在用户的 Agent（Hermes、Alma、Claude Code、Codex CLI 等命令行 harness）之后：以 SQLite 台账记录项目、事项、讨论与决策，监听消息与到期时间，通过内核强制每个 Agent 的权限卡片，仅在需要用户决策时提出一个具体问题。它不替代既有 Agent 与模型，保留用户原有工具链。Web 控制台、CLI 与频道共享同一状态；行动类规则默认以观察模式启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Go 二进制，含内核、CLI、Web 控制台与内置能力包，默认监听 127.0.0.1:7777
- SQLite 台账跨 Agent 保存项目、事项、决策与偏好规则，支持搜索与逐步下钻
- 内核强制执行的权限卡片：十组操作，新 Agent 默认仅开放前三组，决策须显式开启且可撤回
- 决策队列一次呈现一个具体问题，提醒遵循静默时段、合并与阈值

## 适用场景

- 多个 CLI Agent 并行工作时集中接收待决问题，避免逐个终端切换
- 让 Agent 跟踪到期事项、待回复消息与委派任务，会话结束后继续推进
- 通过权限卡片限制 Agent 可执行的操作范围并保留每步审计（apa why）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: APA (Awesome Personal Agent) is an open-source, self-hosted workbench behind your Agent (Hermes, Alma, Claude Code,
> L12: Codex CLI, Pi, or any CLI harness). It watches incoming messages and due dates, keeps projects and work in one SQLi
> L165: These rules are enforced by the APA kernel, not written into prompts for the agent to obey.

## 星数曲线

```mermaid
xychart-beta
    title "xiaohei-info/awesome-personal-agent 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-14", "2026-12-18", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4 --> 14
    line [5, 6, 7, 8, 9, 10, 11, 12, 13, 13]
```

2026-12-03 5 → 2026-12-26 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `bab5025db535` · [字段定义](../../DATASET.md)*
