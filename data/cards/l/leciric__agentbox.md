# leciric/agentbox

⭐ 25 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/leciric/agentbox) · [官网](https://agentbox.linting.dev) · 个人维护

**在本机运行并管理一组 AI 编码 agent 的桌面应用**

Electron 桌面应用，在本地 VM 中为每个编码 agent 分配独立的 Linux 容器、git 分支/worktree、端口与数据库，并配一个可远程观看和接管的桌面浏览器环境；一个 lead 聊天负责创建、简报和调度 agent，agent 的工作附带截图、录像、测试运行等证明材料供人工审查合并。支持 Claude Code、Codex、OpenCode、Cursor、Gemini CLI、GitHub Copilot CLI 六种 AI 工具，使用用户自己的账号。Linux x86_64 正式支持，macOS/Windows 为 alpha。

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

- 每个 agent 独立 Linux 容器（网络、Docker、端口隔离），可快照/分叉/暂停
- 每 agent 配可观看、可接管的桌面与浏览器
- lead 聊天统一调度 agent，项目记忆跨 agent 共享
- 工作附带录像、截图、测试运行等证明，一页审查后合并

## 适用场景

- 在本地并行运行多个编码 agent 而互不冲突
- 通过单一聊天窗口指挥多个 agent 完成开发任务
- 审查 agent 的录像/截图/diff 证明后再合并代码
- 用手机二维码配对远程跟进并回答 agent 提问

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open-source app that runs a team of AI coding agents on your own computer, each with a Linux machine of its own,
> L45: - **Six AI tools, your own accounts.** Claude Code, Codex, OpenCode, Cursor, Gemini CLI and GitHub Copilot CLI in t
> L48: - **Local and open.** Agents run in a VM on your own computer, with the CPUs and memory you give it,

## 星数曲线

```mermaid
xychart-beta
    title "leciric/agentbox 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-27"]
    y-axis "stars" 16 --> 26
    line [17, 18, 19, 22, 23, 25, 25]
```

2026-11-28 17 → 2026-12-27 25（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c8f450affef0` · [字段定义](../../DATASET.md)*
