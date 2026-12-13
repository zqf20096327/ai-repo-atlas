# agentvivekkumar/dontbemichael

⭐ 1,441 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/agentvivekkumar/dontbemichael) · [官网](https://dontbemichael.com) · 个人维护

**给小企业主的多 AI 员工桌面办公应用：对话分派业务工作**

基于 Electron 的桌面应用，在本地运行一支由 Claude Code agent 组成的虚拟办公室：每名团队成员有明确角色、独立文件夹与记忆，管理者 Michael 负责接收指令、按角色路由任务、每小时开站会。支持按业务类型生成 starter 团队、为每个成员分配独立邮箱（Gmail/IMAP 等）并按 Can send/Send on approval/Draft only 控制发信权限、定时任务、持久记忆整理、审批看板与办公室可视化。运行依赖已有的 Claude 订阅或 Anthropic API key，平台为 macOS 与 Windows 11，状态为 early release。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个成员是带角色描述、独立文件夹与持久记忆的 Claude Code agent
- 按成员分配邮箱，支持免审批/审批后发送/仅草稿三级发信控制
- 同一类邮件审批一次后可免问发送，附带快速合规检查
- 本地运行，凭据加密存储，循环失败的任务被接管或停止

## 适用场景

- 让 AI 团队分部门处理客户支持、销售、财务等日常邮件
- 由办公室管理者自动分派任务，只在需要决策时打扰老板
- 定时检查支持邮箱并自动分类回复

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L14: Every team member is an AI agent with a clear job, its own folder, and its own memory. Everything
> L39: Each team member is a Claude Code agent with a specific role
> L44: Everything runs on your computer, on the Claude plan you already have. Each team member has a

## 星数曲线

```mermaid
xychart-beta
    title "agentvivekkumar/dontbemichael 星数(近 15 点)"
    x-axis ["2026-11-14", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 506 --> 1526
    line [591, 594, 595, 596, 595, 594, 593, 592, 594, 593, 592, 793, 1245, 1395, 1441]
```

2026-11-14 591 → 2026-12-13 1,441（+850）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `05c2415eb8c0` · [字段定义](../../DATASET.md)*
