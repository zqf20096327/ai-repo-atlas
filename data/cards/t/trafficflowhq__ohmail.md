# trafficflowhq/ohmail

⭐ 97 · TypeScript · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**自托管/本地优先的邮件日历工具，可选 AI 筛选**

ohmail 是以同意优先为原则的邮件与日历工具，连接用户已有的邮箱（Gmail、iCloud、Fastmail、Microsoft 365 及任意 IMAP 服务器）。核心机制包括首次来信者进入 Screener 等待用户逐一决定、分类整理为 News 与 Receipts 列表、规则存储在邮箱自身的 IMAP 文件夹中。提供 Standalone Desktop、ohmail Cloud 与自托管服务器三种形态，支持 Linux/macOS/Windows/iOS/Android。AI 功能默认关闭，可用 Anthropic/OpenAI key 或通过 Ollama 接本地模型。许可为 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Screener 首次来信需用户同意，规则可读可撤销
- 邮箱保持 IMAP 源头，规则以 JSON 消息存在邮箱内
- AI 可选用 Anthropic/OpenAI key 或经 Ollama 使用本地模型
- 支持 Docker Compose 自托管与桌面/移动/网页多端

## 适用场景

- 自托管一套连接现有邮箱的邮件客户端
- 对陌生发件人逐一审批后再收入收件箱
- 用本地模型做可选的邮件建议与草稿

## 场景标签

 · 领域:效率工具/邮件与日历

## 证据(README 行号)

> L3:  Consent-first, automated mail. and calendar.
> L81: - **AI only if you want it.** Standalone Desktop uses your own Anthropic, OpenAI or OpenCode Go key, or a local mod
> L100: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "trafficflowhq/ohmail 星数(近 8 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-27", "2026-12-10", "2026-12-11"]
    y-axis "stars" 92 --> 98
    line [93, 94, 93, 94, 95, 96, 97, 97]
```

2026-11-12 93 → 2026-12-11 97（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `27b16f747357` · [字段定义](../../DATASET.md)*
