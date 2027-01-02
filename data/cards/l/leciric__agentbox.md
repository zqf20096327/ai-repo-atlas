# leciric/agentbox

⭐ 25 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/leciric/agentbox) · [官网](https://agentbox.linting.dev) · 个人维护

**在本机运行多 AI 编码代理团队的开源桌面应用**

Electron 桌面应用：为每个编码代理（Claude Code、Codex、OpenCode、Cursor、Gemini CLI、GitHub Copilot CLI）分配独立的 Linux 容器/VM，含独立分支、worktree、Docker、端口与可观看接管的桌面浏览器。项目 chat 中的 lead 负责创建并调度代理、传递问题、维护项目记忆；代理以截图、录像、测试运行等作为工作证明，用户在同一窗口审查并合并。要求 8 GB 内存、/dev/kvm、30 GB 磁盘；macOS 与 Windows 版为 alpha。远程环境依赖非开源的 hub 程序。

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

- 每个代理获得独立 Linux 容器：独立网络、Docker、端口与可观看/接管的桌面浏览器
- lead chat 创建、简报并调度代理，维护跨代理共享的项目记忆
- 工作证明页面：录像、截图、测试运行、diff 一页汇总，可审查后合并
- 六个编码代理工具接入，支持多 Claude/GitHub 账户与 token 消耗统计

## 适用场景

- 在本机并行运行多个 AI 编码代理而互不冲突
- 通过观看桌面与录像审查代理的实际工作再合并代码
- 用手机扫码跟进代理进度、回答问题并合并

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open-source app that runs a team of AI coding agents on your own computer, each with a Linux machine of its own,
> L35: - **A lead that directs the agents.** The project's chat creates agents, briefs them, answers
> L48: - **Local and open.** Agents run in a VM on your own computer, with the CPUs and memory you give it,

## 星数曲线

```mermaid
xychart-beta
    title "leciric/agentbox 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-19", "2027-01-02"]
    y-axis "stars" 17 --> 26
    line [18, 19, 22, 23, 25, 25]
```

2026-12-04 18 → 2027-01-02 25（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a7ceabb1cb24` · [字段定义](../../DATASET.md)*
