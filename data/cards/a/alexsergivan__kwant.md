# alexsergivan/kwant

⭐ 748 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的 AI 机器人团队运行时：多 bot 协作+审批+例行任务**

以单个约 50MB Rust 二进制（内嵌 React 界面）提供的自托管应用，组织多个各具角色、模型与规则的 bot：bot 间通过 @mention 移交工作，任务以 Mission board 卡片跟踪，仅在 kwant 检查、队友或用户确认后标记 Verified。支持多空间隔离、按计划的例行任务、风险步骤审批卡（支付类始终询问）、带引文校验的事实引用。桌面端提供 macOS/Linux/Windows 安装包，也可跑在服务器上。面向想在自己账号和服务器上运行 bot 团队的个人与团队。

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

- bot 间 @mention 移交工作，消息自动路由到合适的 bot
- 任务仅在检查通过后标记 Verified，附证据回执
- 风险步骤审批卡机制，支付类命令始终要求确认
- 每引擎可配置多个账号，用量耗尽自动切换下一账号

## 适用场景

- 在自己服务器上托管一个多 bot 协作团队，不依赖第三方托管服务
- 让 bot 自动处理聊天、邮件与 GitHub 未完成事项，风险操作前人工审批
- 按时间表运行例行检查任务并汇总到收件箱
- 用多个 Claude/Grok/OpenAI 账号做用量故障切换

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
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 695 --> 750
    line [721, 699, 702, 700, 699, 703, 704, 708, 710, 714, 715, 717, 715, 717, 718, 723, 724, 725, 735, 741, 742, 744, 745, 746]
```

2026-11-28 721 → 2026-12-27 746（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `19af7b69bd14` · [字段定义](../../DATASET.md)*
