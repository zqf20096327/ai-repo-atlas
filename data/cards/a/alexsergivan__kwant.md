# alexsergivan/kwant

⭐ 742 · Rust · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的多 AI bot 团队二进制：协作、审批与定时任务**

以单个约 40 MB Rust 二进制（内嵌 React Web 应用）运行的多 bot 协作系统：每个 bot 有独立角色与模型，通过 @mention 互相交接任务，任务以卡片形式呈现在 Mission board 上，仅在 kwant 自身运行检查通过后标记为 Verified。支持多个 space 隔离场景、按风险触发的审批卡（支付类操作始终询问）、定时 routines、IMAP/GitHub 只读的未完成事项发现。运行依赖已有的 Claude/Codex/Grok CLI 账号或 Anthropic/OpenAI/xAI API key。提供 macOS/Linux/Windows 桌面应用与服务器二进制，AGPL-3.0 许可，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制自托管，含桌面端（macOS/Linux .deb/AppImage/Windows beta）
- 任务仅在 kwant 自行运行检查后标记 Verified 并保留凭证
- 风险步骤审批卡机制，支付命令在所有模式下始终询问
- 每引擎多账号与优先级排序，额度用尽自动切换

## 适用场景

- 在本地或服务器托管自己的多 bot 协作团队
- 让 bot 自动执行任务但高风险命令需人工审批
- 把工作和个人事务分成独立 space 分别配置 bot 与账号

## 场景标签

`多智能体` `AI 助手` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A team of AI bots on your laptop or server. The lead bot hands work to the others, risky steps wait for your OK, an
> L38: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 
> L49: - **Every account you have.** Several accounts per engine: Claude, Codex or Grok CLI logins, Anthropic, OpenAI or x

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 695 --> 746
    line [701, 710, 711, 721, 699, 702, 700, 699, 703, 704, 708, 710, 714, 715, 717, 715, 717, 718, 723, 724, 725, 735, 741, 742]
```

2026-11-25 701 → 2026-12-24 742（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `1c67e90f3d1b` · [字段定义](../../DATASET.md)*
