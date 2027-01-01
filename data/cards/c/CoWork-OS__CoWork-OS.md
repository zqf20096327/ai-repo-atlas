# CoWork-OS/CoWork-OS

⭐ 596 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护 · 中文 README

**本地运行的桌面 AI Agent 应用，可接任意云端或本地模型**

基于 Electron 的桌面应用，运行在 macOS、Windows 和 Linux 上。用户给 Agent 描述任务（如整理发票生成表格），逐步审批命令与文件变更，结果在对话旁打开。核心机制包括：CoWork 自带 Agent 可接入 ChatGPT、OpenRouter、Grok、API key 或 Ollama/LM Studio 本地模型；可托管用户已装的 Claude Code、Codex 等外部 Agent；Studio 支持多 Agent 分工协作与消息频道；工作数据与历史存储在本地。部分特性依赖 macOS 或 Windows，Linux 功能有差异；应用未经 Apple/Microsoft 证书签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自带 Agent 支持云端模型、API key 与 Ollama/LM Studio 本地模型接入
- 可运行用户已安装的 Claude Code、Codex、GitHub Copilot、Cursor 等 Agent 程序
- Studio 多 Agent 分工协作：角色分配、共享频道、文件提交与审批流程
- 支持浏览器接管、邮件日历审批、定时 Bots/Automations 与可编辑的本地记忆

## 适用场景

- 给 Agent 一个发票文件夹，让它生成按供应商汇总的表格并逐条审批
- 在 Studio 中组建写作/研究团队，多 Agent 分章协作并人工审批成稿
- 通过 WhatsApp/Slack/Discord 等聊天渠道向 Agent 下达任务
- 用 Ollama 本地模型在桌面上处理文件而不依赖云端订阅

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The free, open-source Claude Cowork alternative: one desktop app for your AI agents.
> L17: Give an agent a folder of invoices and ask for totals by vendor. Review the command it wants to run, then open the 
> L104: - **CoWork's own agent, with the model you choose.** Sign in with ChatGPT, OpenRouter or Grok, add an API key for 

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 558 --> 599
    line [561, 562, 563, 565, 568, 570, 571, 572, 574, 575, 577, 579, 580, 581, 584, 585, 586, 587, 588, 591, 592, 594, 596]
```

2026-12-03 561 → 2027-01-01 596（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d6818d33b11a` · [字段定义](../../DATASET.md)*
