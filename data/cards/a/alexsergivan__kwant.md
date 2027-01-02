# alexsergivan/kwant

⭐ 751 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的 AI bot 团队：分派、审批与例行任务**

单二进制自托管应用，在一台笔记本或服务器上运行多个 AI bot 组成的团队：lead bot 将任务分派给其他 bot，风险步骤（如支付、部署命令）等待用户批准，任务需通过检查才标记为 Verified 并保留凭据。支持 spaces 隔离工作与个人账号，可复用已有的 Claude/ChatGPT/Grok 登录或 API key，额度用尽自动切换。提供 routines 定时任务、手机端审批、MCP 工具与浏览器操作，AGPL-3.0 许可，无遥测。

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

- lead bot 分派任务给其他 bot，完成后由 kwant/队友/用户检查才标记 Verified
- Dev mode 检查密钥泄漏、虚构包与被削弱的测试，第二个 bot 复审代码变更
- 复用已有的 Claude/Codex/Grok 登录或 API key，账号额度用尽自动切换下一个
- 自然语言设置例行任务（如每天早上检查错误），支持 Helm 部署到 Kubernetes

## 适用场景

- 让 bot 团队代为处理开发、研究、写作类任务并在关键步骤人工审批
- 在手机上集中处理各 bot 等待你决策的事项
- 把工作和个人账号分开，各自维护独立的 bot 与频道
- 在自有服务器或 Kubernetes 上自托管替代托管类 AI bot 服务

## 场景标签

`多智能体` `AI 助手` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3:  A team of AI bots on your laptop or server. The lead bot hands work to the others, risky steps wait for your OK, an
> L58: **Your spaces, your accounts.** Keep work and home apart, each with its own bots. Use the Claude, Codex or Grok log

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 694 --> 756
    line [699, 703, 704, 708, 710, 714, 715, 717, 715, 717, 718, 723, 724, 725, 735, 741, 742, 744, 745, 746, 748, 750, 751, 751]
```

2026-12-03 699 → 2027-01-02 751（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `a80ce46a958f` · [字段定义](../../DATASET.md)*
