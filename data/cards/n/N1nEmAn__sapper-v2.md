# N1nEmAn/sapper-v2

⭐ 3,276 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/N1nEmAn/sapper-v2) · [官网](https://github.com/N1nEmAn/nvwabase) · 组织维护 · 中文 README

**多智能体自主渗透测试编排框架，面向 CTF 与授权安全测试**

sapper-v2 是一个多智能体编排框架（multi-agent orchestration harness），用于授权渗透测试与 CTF 竞赛场景。核心机制：指挥官读取战况并分发任务，将军与士兵在 tmux 窗格中并行执行，watchdog 纯脚本负责崩溃重启、key 轮换与收尾；知识沉淀到分层 fact-intent graph（title/summary/evidence 三层）。不绑定特定模型或 CLI，agent 与模型均可通过命令行参数或环境变量替换。设计面向腾讯攻防竞赛环境，脱离竞赛平台需自行提供或 stub 平台接口；仅限授权安全测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多角色分工编排：commander / general / scout / soldier / signalman
- agent CLI 与模型可自由替换（Claude Code / Codex / 任意交互式 CLI；任意模型）
- 分层 fact-intent graph 作为外置历史记忆，可换用向量库或关系库等存储
- 模型分层调度：指挥层与执行层使用不同模型以控制 token 消耗

## 适用场景

- 参加 CTF 攻防竞赛的自动化解题
- 授权渗透测试中的多智能体分工协作
- 基于 nvwabase 基座改造成办公/科研等长周期协作场景

## 场景标签

`多智能体` `网络安全` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L37: **sapper is a multi-agent orchestration harness, not a single agent.** It does
> L38: not bind to any specific AI model or CLI — you can freely swap the agent and
> L43: |**Agent CLI**|`nuwa spawn --agent <cmd>` or env var|Claude Code / Codex / Code Buddy / DeepSeek / any interactive 

## 星数曲线

```mermaid
xychart-beta
    title "N1nEmAn/sapper-v2 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2814 --> 3311
    line [2855, 2881, 2905, 2927, 2953, 2979, 2996, 3011, 3016, 3037, 3053, 3059, 3099, 3108, 3120, 3139, 3148, 3159, 3169, 3180, 3182, 3193, 3250, 3262, 3270, 3270]
```

2026-12-04 2,855 → 2027-01-02 3,270（+415）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `fd4c48f9fa8c` · [字段定义](../../DATASET.md)*
