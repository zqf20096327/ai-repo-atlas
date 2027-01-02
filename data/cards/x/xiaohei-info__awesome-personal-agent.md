# xiaohei-info/awesome-personal-agent

⭐ 15 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/xiaohei-info/awesome-personal-agent) · [官网](https://xiaohei-info.github.io/awesome-personal-agent/) · 个人维护 · 中文 README

**自托管的个人 Agent 工作台：跟踪事项与决策队列**

APA（Awesome Personal Agent）是一个开源自托管工作台，作为 CLI Agent（Hermes、Alma、Claude Code、Codex CLI 等）背后的账本与决策队列。它以单个 Go 二进制运行，监听 127.0.0.1:7777，用 SQLite 记录项目、事项与决定，监视到期项与来源消息，仅在需要用户决策时提出具体问题。权限由内核强制的每-Agent 权限卡控制，规则可先以观察模式运行；提供 Web 控制台、CLI 与 Telegram 扩展。需 macOS/Linux amd64/arm64。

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

- 单个 Go 二进制，含内核、CLI、Web 控制台与内置能力包，SQLite 账本
- 内核强制的每-Agent 权限卡（十个动作组），外部内容仅作材料不作指令
- 决策队列一次一个问题，规则可先以观察模式（Trial）运行
- apa why 可回放每步决策的来源、规则与判断

## 适用场景

- 多终端多 Agent 工作时统一跟踪待办与到期项
- 让 Agent 在会话结束后继续推进委托工作并在需要时来询问
- 审计 Agent 的每一步决策来源与权限依据

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: APA (Awesome Personal Agent) is an open-source, self-hosted workbench behind your Agent (Hermes, Alma, Claude Code,
> L22: > Single Go binary (kernel, CLI, Web console, built-in capability packs), listening on `127.0.0.1:7777` by default.

## 星数曲线

```mermaid
xychart-beta
    title "xiaohei-info/awesome-personal-agent 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-14", "2026-12-18", "2026-12-21", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 4 --> 15
    line [5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 14]
```

2026-12-03 5 → 2027-01-02 14（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e759ad45bde3` · [字段定义](../../DATASET.md)*
