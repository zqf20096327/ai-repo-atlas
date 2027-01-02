# CoWork-OS/CoWork-OS

⭐ 596 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护

**开源桌面 AI agent 应用：在本地电脑上运行和编排多个 AI agent**

基于 Electron 的桌面应用，支持 macOS/Windows/Linux。用户给 agent 指定文件夹任务（如整理发票生成表格），逐条审批命令后查看产出文件。核心机制：可接入自研 agent 或外部 agent（Claude Code、Codex 等 CLI），通过 OpenRouter/API key/本地模型（Ollama、LM Studio）提供模型；Studio 模块支持多 agent 分工协作、消息频道、文件版本审批；工作数据与历史本地存储。注意事项：应用未经 Apple/Microsoft 签名，部分功能仅限 macOS/Windows，外部 agent 在沙箱外以用户权限运行。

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

- 单应用编排多个 agent（Claude Code、Codex、GitHub Copilot 等 CLI）并统一审批与交付
- Studio 多 agent 协作：角色分工、共享频道、文件提交与版本审批
- 模型接入方式多样：订阅登录、API key、OpenRouter、Ollama/LM Studio 本地模型
- 日常功能：邮件分类回复、浏览器接管、定时 bot 与自动化、可编辑的记忆文件

## 适用场景

- 让 agent 整理本地文件夹里的文件并生成表格、文档等交付物
- 在 Studio 里组建多 agent 团队协作写报告并逐版本审批
- 通过 WhatsApp/Telegram/Slack/Discord 等渠道远程给 agent 派任务
- 在本地 Mac 上跑模型，离线或隐私场景下使用 agent

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The free, open-source Claude Cowork alternative: one desktop app for your AI agents.
> L21: Use CoWork's own agent with a cloud or local model, or bring an agent you already use. CoWork stores your work and 
> L106: - **CoWork's own agent, with the model you choose.** Sign in with ChatGPT, OpenRouter or Grok, add an API key for 

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 23 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 559 --> 599
    line [562, 563, 565, 568, 570, 571, 572, 574, 575, 577, 579, 580, 581, 584, 585, 586, 587, 588, 591, 592, 594, 596, 596]
```

2026-12-04 562 → 2027-01-02 596（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7fe43437d183` · [字段定义](../../DATASET.md)*
