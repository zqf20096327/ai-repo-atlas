# cosmicstack-labs/mercury-agent

⭐ 4,077 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/cosmicstack-labs/mercury-agent) · [官网](https://mercuryagent.sh/) · 组织维护 · 中文 README

**本地常驻的个人 AI agent：多渠道接入、权限管控与记忆**

以单个后台进程运行的常驻 agent：用户可通过终端、Telegram、Discord、Slack、Signal 与本地 Web 仪表盘与其对话，共享同一份磁盘记忆与权限配置。机制上包含按文件夹的读写权限范围、shell 黑名单与审批提示、每日 token 预算、SQLite 存储的 Second Brain 记忆系统、约 50 个内置工具及可安装技能；附带 Mercury Code（仓库内编程环境，构建/测试通过才报成功）与 Mercury Bots（持久化专家子代理）。MIT 许可，需 Node.js 22+ 或使用独立二进制安装。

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

- 单后台进程统一多渠道接入：终端/Telegram/Discord/Slack/Signal/Web
- 权限体系：shell 黑名单、按文件夹读写范围、审批提示、SSRF 防护
- Second Brain：SQLite+FTS5 本地记忆，10 种记忆类型自动抽取与召回
- 每日 token 预算与多 provider 自动回退

## 适用场景

- 通过 Telegram/Discord 随时与本地常驻 agent 对话并下达任务
- 让 agent 在仓库内执行编程任务并要求测试通过才完成
- 用带预算与权限的持久化 bot 团队按日程自动化研究、写作与交付

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L27: Mercury is an open-source agent with a personality you write yourself, a memory that stays on your disk, and a perm
> L45: |**Models**|DeepSeek, OpenAI, Anthropic, Grok, Ollama (cloud and local), LM Studio, any OpenAI-compatible endpoint,

## 星数曲线

```mermaid
xychart-beta
    title "cosmicstack-labs/mercury-agent 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 3400 --> 4138
    line [3620, 3651, 3679, 3690, 3748, 3752, 3756, 3461, 3885, 3891, 3897, 3901, 3902, 3914, 3996, 4027, 4032, 4039, 4045, 4050, 4055, 4060, 4066, 4071, 4075, 4076, 4077]
```

2026-10-27 3,620 → 2026-11-29 4,077（+457）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f00186206e4a` · [字段定义](../../DATASET.md)*
