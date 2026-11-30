# trafficflowhq/ohmail

⭐ 96 · TypeScript · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**基于自有 IMAP 邮箱的同意优先邮件客户端，AI 分拣可选**

连接用户既有邮箱（Gmail、iCloud、Fastmail、Microsoft 365 及任意 IMAP 服务器）的邮件客户端：首次发件人需经 Screener 确认后入箱，规则以可读形式存于邮箱本身，归类动作是真实 IMAP 移动，邮箱保持数据源。提供新闻/账单分列、对话视图、即时搜索、键盘优先操作、稍后回复、跟踪像素拦截等功能。AI 为可选：桌面版可配 Anthropic/OpenAI/OpenCode Go 或经 Ollama 的本地模型；Cloud 与自托管服务器各有 AI 来源。提供桌面安装包、手机 App 与 Docker Compose 自托管，AGPL-3.0。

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

- Screener 首次发件人确认机制，规则存于邮箱本身
- AI 分拣与草稿可选，支持本地模型（Ollama）或云端密钥
- 提供 macOS/Windows/Linux 安装包与 Docker Compose 自托管服务器
- 无使用遥测，识别到的跟踪像素默认拦截

## 适用场景

- 在自有 IMAP 邮箱上做首次发件人筛选与自动归档
- 自托管邮件服务并按需接入本地 LLM 分拣
- 多端（桌面/手机/网页）使用同一邮箱且设置随邮箱携带

## 场景标签

 · 领域:邮件/效率工具

## 证据(README 行号)

> L81: - **AI only if you want it.** Standalone Desktop uses your own Anthropic, OpenAI or OpenCode Go key, or a local mod
> L137: ## How ohmail organizes inside your mailbox

## 星数曲线

```mermaid
xychart-beta
    title "trafficflowhq/ohmail 星数(近 12 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-27", "2026-11-30"]
    y-axis "stars" 86 --> 97
    line [87, 88, 87, 88, 92, 93, 94, 93, 94, 95, 96, 96]
```

2026-10-28 87 → 2026-11-30 96（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5f8ae3a80592` · [字段定义](../../DATASET.md)*
