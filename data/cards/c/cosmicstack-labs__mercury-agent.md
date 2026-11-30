# cosmicstack-labs/mercury-agent

⭐ 4,079 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/cosmicstack-labs/mercury-agent) · [官网](https://mercuryagent.sh/) · 组织维护

**本地常驻 AI agent：权限加固工具+记忆+多渠道访问**

以单个后台进程运行的本地 AI agent，通过终端 UI、Telegram、Discord、Slack、Signal、本地 Web 面板等多个渠道访问同一实例。机制上包括：基于 Markdown 文件（soul.md 等）自定义人格、SQLite 存储的本地记忆（Second Brain）、shell 命令黑名单与按文件夹的读写权限范围、每轮与每日 token 预算限制、多 provider 自动回退。附带 Mercury Code（经构建/测试验证后才报完成）与 Mercury Bots（持久化专属子 agent，按计划执行任务）。安装器提供独立二进制，npm 路径需 Node.js 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 50 个内置工具（文件、shell、git、GitHub、网络、调度器、记忆、子 agent）
- 权限系统：shell 黑名单、文件夹级读写范围、审批提示、SSRF 防护、日志密钥脱敏
- Second Brain 本地记忆：SQLite+FTS5，10 种记忆类型，每小时整合
- 后台守护进程支持崩溃恢复与各 OS 登录服务，7×24 运行

## 适用场景

- 通过 Telegram/Discord 随时与同一常驻 agent 对话并交付文件
- 让 Mercury Code 在仓库内规划并执行编码任务，测试通过才报完成
- 用 Mercury Bots 组建定时执行研究与写作的 agent 舰队
- 用 Kanban 与调度器按卡片顺序推进任务并跟踪 token 消耗

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L27: Mercury is an open-source agent with a personality you write yourself, a memory that stays on your disk, and a perm
> L29: It reads and writes your files, runs commands, ships code through git and GitHub, researches the web and keeps a sc
> L45: |**Models**|DeepSeek, OpenAI, Anthropic, Amazon Bedrock, Grok, Ollama (cloud and local), LM Studio, any OpenAI-comp

## 星数曲线

```mermaid
xychart-beta
    title "cosmicstack-labs/mercury-agent 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 3400 --> 4140
    line [3651, 3679, 3690, 3748, 3752, 3756, 3461, 3885, 3891, 3897, 3901, 3902, 3914, 3996, 4027, 4032, 4039, 4045, 4050, 4055, 4060, 4066, 4071, 4075, 4076, 4077, 4079]
```

2026-10-28 3,651 → 2026-11-30 4,079（+428）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `aee0a582c4b3` · [字段定义](../../DATASET.md)*
