# trafficflowhq/ohmail

⭐ 96 · TypeScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**自托管邮件日历客户端：先征得同意再筛选邮件，AI 可选**

面向个人用户的邮件与日历客户端，连接既有 Gmail、iCloud、Fastmail、Microsoft 365 及任意 IMAP 邮箱。核心机制包括首次来信需用户按地址或域名放行的 Screener、新闻与收据分类、对话视图、即输即答的搜索与键盘优先操作；归档以真实 IMAP 移动实现，规则存储在邮箱自身，邮箱仍是数据源。AI 建议与草拟默认关闭，可选接入 Anthropic/OpenAI key、本地 Ollama 模型或云计划额度。支持 Linux/macOS/Windows/iOS/Android 安装包与 Docker Compose 自托管服务器；许可 AGPL-3.0。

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

- Screener 首次来信筛选：按地址或域名一次决定，规则可读、可改、可撤销
- AI 为可选项：Anthropic/OpenAI key、本地 Ollama 模型或云内置 AI，默认关闭
- IMAP 真实移动归档，规则与设置以版本化 JSON 存于邮箱本身
- Docker Compose 自托管服务器，支持 amd64 与 arm64 预构建镜像

## 适用场景

- 在自有 IMAP 邮箱上实现同意优先的来信筛选
- 自托管邮件服务器，数据留在自己的机器上
- 用本地模型对邮件做可选的 AI 建议与草拟
- 跨桌面与手机同步使用同一邮箱的整理设置

## 场景标签

 · 领域:个人效率/邮件工具

## 证据(README 行号)

> L3:  Consent-first, automated mail. and calendar.
> L81: - **AI only if you want it.** Standalone Desktop uses your own Anthropic, OpenAI or OpenCode Go key, or a local mod
> L72: Run the whole stack on your own box with Docker Compose.

## 星数曲线

```mermaid
xychart-beta
    title "trafficflowhq/ohmail 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-27", "2026-12-07"]
    y-axis "stars" 87 --> 97
    line [88, 92, 93, 94, 93, 94, 95, 96, 96]
```

2026-11-07 88 → 2026-12-07 96（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1ff390ddfc85` · [字段定义](../../DATASET.md)*
