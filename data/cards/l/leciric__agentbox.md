# leciric/agentbox

⭐ 25 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/leciric/agentbox) · [官网](https://agentbox.linting.dev) · 个人维护

**在本地电脑编排一组 AI 编码 agent 的桌面应用**

在用户自己的电脑上通过 VM 运行多个 AI 编码 agent：每个 agent 获得独立的 Linux 容器（独立网络、Docker、端口、数据库）、独立分支与 worktree，并配有可观看、可接管的桌面与浏览器。一个 lead 聊天负责创建与调度 agent、转交提问、维护项目记忆。agent 在真实应用中测试并保留截图与录屏作为证明。支持 Claude Code、Codex、OpenCode、Cursor、Gemini CLI、GitHub Copilot CLI 六种工具，使用用户自己的账号。Linux 正式支持，macOS/Windows 为 alpha，需 8 GB 内存与 /dev/kvm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 独立 Linux 容器：独立网络、Docker 与全部端口
- lead 聊天调度 agent 并维护跨 agent 的项目记忆
- agent 以截图/录屏/测试运行/diff 作为工作证明供审查后合并
- 手机扫码配对，可实时跟进并合并

## 适用场景

- 在自己的电脑上并行运行多个编码 agent 开发同一项目
- 通过 lead 对话统一指挥多个 agent 而非开多个终端
- 审查 agent 附带的录屏与测试证明后再合并代码

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open-source app that runs a team of AI coding agents on your own computer, each with a Linux machine of its own,
> L18: Tell a project's **lead** what you want. It starts the agents the work needs, each one Claude
> L68: ||AgentBox|T3 Code|Conductor|Claude Squad|Vibe Kanban|Codex cloud|

## 星数曲线

```mermaid
xychart-beta
    title "leciric/agentbox 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-24"]
    y-axis "stars" 16 --> 26
    line [17, 18, 19, 22, 23, 25, 25]
```

2026-11-28 17 → 2026-12-24 25（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0ac8c6028bdd` · [字段定义](../../DATASET.md)*
