# alexsergivan/kwant

⭐ 723 · Rust · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的 AI 机器人团队应用：多 bot 分工协作与审批**

以单个 Rust 二进制（内嵌 React web 应用，约 40 MB）交付的自托管多机器人协作应用：机器人通过 @mention 交接工作，任务在 Mission 看板上以卡片流转，仅当 kwant 自行运行检查（如测试、文件校验）后任务才标记 Verified；支持按空间隔离 bot/账号/审批规则、定时 routines、风险步骤审批卡（支付类命令始终询问）。引擎可复用已有的 Claude/Codex/Grok CLI 登录或 Anthropic/OpenAI/xAI API key，支持多账号优先级与用尽自动切换。提供 macOS/Linux/Windows 桌面应用、服务器部署与手机访问；Windows 版与 Linux 应用为 beta，Grok 与 VM 模式在 Windows 暂不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 ~40 MB Rust 二进制，web 应用内嵌，无遥测、无注册
- 任务仅在 kwant 自行运行检查后标记 Verified，并保留证据回执
- 每引擎多账号（CLI 登录或 API key），用量耗尽自动切换下一个
- 风险步骤审批卡：git push、网络调用、支付始终询问；每 bot 可配规则与可访问站点

## 适用场景

- 在一台笔记本或服务器上自托管自己的 AI bot 团队
- 把工作/个人项目/家庭分成独立空间，各配机器人与账号
- 让 bot 定时执行任务（如每日晨检错误日志）并在需要时找我审批
- bot 写代码时由未参与编写的 bot 审查 PR，push 前强制确认

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L38: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 
> L44: - **A team, not a chat tab.** Each bot has its own role, voice ("soul") and model. Bots @mention each other to hand
> L49: - **Every account you have.** Several accounts per engine: Claude, Codex or Grok CLI logins, Anthropic, OpenAI or x

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 24 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 677 --> 727
    line [699, 682, 681, 683, 691, 701, 710, 711, 721, 699, 702, 700, 699, 703, 704, 708, 710, 714, 715, 717, 715, 717, 718, 723]
```

2026-11-19 699 → 2026-12-18 723（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `a0c09f766b7e` · [字段定义](../../DATASET.md)*
