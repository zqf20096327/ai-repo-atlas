# arturict/tagvico-ai

⭐ 36 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/arturict/tagvico-ai) · [官网](https://tagvico.arturf.ch/) · 个人维护

**为 Paperless-ngx 家庭用户提供文档行动管理与审批式 AI 助手**

自托管的 Paperless-ngx 伴侣应用：将信件与 PDF 转为带责任人、截止日期和最多 100 步清单的 Action Case，提供全家庭待办页、审批卡片、审计日志，以及可选择的 Telegram/Discord 通道。AI 伴侣可读取授权文档并起草修改，所有写入须经 owner/成人审批（Review first 默认模式）；可选的元数据填写工具在 Review 或 Automatic 模式下运行。依赖运行中的 Paperless-ngx 实例与 API token，单容器加 SQLite 部署，v2 时代的部分功能（OCR rescue、部分适配器）处于维护模式。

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

- Action Case：每个文档一个案件，含优先级、责任人、截止日期、审计日志与清单步骤
- AI 伴侣所有写入须经审批，无 shell/文件系统工具
- 支持 OpenRouter、Ollama 本地推理、OpenAI、ChatGPT 订阅登录等多种模型接入
- 单容器+持久卷+SQLite，面向 homelab 部署

## 适用场景

- 家庭文档（信件/账单）产生期限与任务后自动分派给成员跟进
- 在 Paperless-ngx 上以审批制方式自动填写标题、标签等元数据
- 通过 Telegram/Discord 让家庭成员搜索、上传并批准 AI 提议

## 场景标签

`AI 助手` `文档解析` · 领域:对话与助手

## 证据(README 行号)

> L10: **The private Action Center and Household Companion for Paperless-ngx.** Turn
> L34: - **Your choice of model** — the Companion uses Vercel AI SDK v6 for OpenCode Go, OpenRouter, OpenAI, and compatibl

## 星数曲线

```mermaid
xychart-beta
    title "arturict/tagvico-ai 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-24", "2026-12-26"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-27 35 → 2026-12-26 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d0edb6a8bbd2` · [字段定义](../../DATASET.md)*
