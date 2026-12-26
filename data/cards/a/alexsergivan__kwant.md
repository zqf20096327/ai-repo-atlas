# alexsergivan/kwant

⭐ 745 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的 AI 机器人团队服务：多 bot 分工协作与审批**

以单个 Rust 二进制形式自托管的多 bot 协作平台：bot 之间通过 @mention 移交工作，Mission board 以卡片跟踪任务，仅在校验通过后标记 Verified；按空间隔离 bots、账号与例行任务；支持 Claude/Codex/Grok CLI 登录、Anthropic/OpenAI/xAI API key 及自定义兼容服务器多账号回退。风险步骤（git push、支付等）默认弹出审批卡。以 Rust + React 实现，二进制内置 Web 应用，提供 macOS/Linux/Windows(beta) 桌面应用与服务器二进制，无遥测，AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 bot 团队协作：@mention 移交、路由到匹配 bot、团队 lead 汇总
- 任务 Verified 须通过 kwant 检查、队友复核或用户确认，附证据回执
- 多引擎多账号管理与用量耗尽自动回退，支持自定义兼容服务器
- 风险步骤审批机制：支付类操作在所有模式下必须确认

## 适用场景

- 个人或小团队在自有服务器上运行多个分工 bot
- 让 bot 自动化例行任务并保留人工审批控制
- 按工作/个人项目分空间管理 bot 与 AI 账号

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L38: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 
> L49: - **Every account you have.** Several accounts per engine: Claude, Codex or Grok CLI logins, Anthropic, OpenAI or x

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 695 --> 749
    line [711, 721, 699, 702, 700, 699, 703, 704, 708, 710, 714, 715, 717, 715, 717, 718, 723, 724, 725, 735, 741, 742, 744, 745]
```

2026-11-27 711 → 2026-12-26 745（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `7e43771710ce` · [字段定义](../../DATASET.md)*
