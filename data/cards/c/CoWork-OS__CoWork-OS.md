# CoWork-OS/CoWork-OS

⭐ 587 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护 · 中文 README

**本地运行的桌面 AI 代理应用：代用户操作文件、收件箱、浏览器与定时任务**

开源桌面 AI 代理应用（macOS/Windows，Electron），在本机运行并替用户完成实际工作：处理文件与文档生成电子表格/PDF/网页、浏览网页并产出带来源的报告、起草邮件回复、按计划运行的聊天机器人（Telegram/Slack/Discord/WhatsApp）、3D 模型生成与代码操作。模型经 API key、OpenRouter 登录或本地 Ollama/LM Studio 自选。安全机制包括时间线逐步可视化、访问配置档（默认 Ask for approval 在工作区外暂停询问）、本地 markdown 记忆、混合后量子密钥交换与 AES-256 密钥加密。Linux 提供无头服务器与 Docker 自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型自由接入：OpenRouter 免费模型、ChatGPT 登录、本地 Ollama/LM Studio、多家 API key
- 默认 Ask for approval 配置：工作区外动作（发送/联网/凭证/导出）先征求批准
- 本地优先：工作区、记忆、技能与历史留在本机，记忆为可编辑的本地 git markdown
- 可从 Hermes/OpenClaw/Claude Code/Cursor 导入既有配置

## 适用场景

- 让代理把一批发票文件夹整理成带汇总的电子表格
- 收件箱自动分类与起草回复，发送前人工批准
- 定时机器人向 Telegram/Slack 发送晨报
- 在可见浏览器窗口中执行调研并拿到带来源的报告

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L17: CoWork OS is a free, open-source alternative to Claude Cowork: an AI agent desktop app for macOS and Windows that d
> L67: ## Install
> L84: npm install -g cowork-os

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 551 --> 590
    line [554, 555, 557, 559, 561, 562, 563, 565, 568, 570, 571, 572, 574, 575, 577, 579, 580, 581, 584, 585, 586, 587]
```

2026-11-27 554 → 2026-12-26 587（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `59cc68534316` · [字段定义](../../DATASET.md)*
