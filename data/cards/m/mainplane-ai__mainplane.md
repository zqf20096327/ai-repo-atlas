# mainplane-ai/mainplane

⭐ 1,107 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mainplane-ai/mainplane) · [官网](https://mainplane.ai) · 组织维护

**开源自托管 agent 编排框架，自有机器上运行并管理多台设备上的 bot**

Mainplane 是一个开源的 agent harness 与多机工作区：用户以自己的 Claude、Codex 或 OpenCode Go 订阅创建 bot，在自有机器上运行，并通过终端、浏览器或手机访问。架构分 server（控制面，保存状态与密钥、内置 WireGuard 组网）与 worker（执行 agent 命令）。功能包括项目视图与仪表盘、orchestrator 拆分任务给 subagents、手机端完整操作、跨机共享文件与内存、终端 UI。MIT 许可，自托管；请求会经过外部 LLM 提供方，默认 Web 链接走 Cloudflare 隧道。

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

- server/worker 多机架构，内置 WireGuard 私有组网，无需 Tailscale
- orchestrator bot 拆分项目并编排 subagents
- 通过自有 Claude/ChatGPT/OpenCode Go 订阅或 API key 或本地模型驱动
- 手机、浏览器、终端三端同步访问项目与 agent 会话

## 适用场景

- 把整个项目交给一个 bot 拆分并协调多个 subagents 完成
- 在手机上查看和控制家里/机房机器上运行的 agent
- 多台 Mac/Windows/Linux 机器间共享文件与 agent 记忆

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Mainplane is an open source agent harness and multi-machine workspace. Bring your own Claude, Codex, or OpenCode Go
> L44: - Hand off a whole project to a bot. It splits up the work and orchestrates subagents to get it done.
> L86: Claude Code and Codex are coding agents in one terminal on one machine. Mainplane is a harness for many agents acro

## 星数曲线

```mermaid
xychart-beta
    title "mainplane-ai/mainplane 星数(近 18 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1035 --> 1113
    line [1041, 1042, 1043, 1046, 1051, 1053, 1055, 1058, 1059, 1063, 1070, 1077, 1079, 1078, 1102, 1106, 1107, 1107]
```

2026-12-10 1,041 → 2027-01-02 1,107（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f0a52a065bae` · [字段定义](../../DATASET.md)*
