# trafficflowhq/ohmail

⭐ 98 · TypeScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**自托管邮件日历工具：在现有邮箱上做同意优先的自动整理，AI 可选**

ohmail 是连接既有邮箱（Gmail、iCloud、Fastmail、Microsoft 365 及任意 IMAP 服务器）的邮件与日历整理工具，提供 Cloud 托管、自托管服务器（Docker Compose）和桌面应用三种运行方式，支持 Mac、Windows、Linux、iOS、Android。核心机制包括：首次来信进入 Screener 由用户决定是否放行、将整理决策存为可撤销规则、规则与设置以 JSON 消息保存在邮箱本身、通过真实 IMAP 移动归档。AI 功能默认关闭，需用户自行启用，可用本地 Ollama 模型或自备 API key。许可为 AGPL-3.0。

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

- Screener 机制：首次来信需用户按地址或域名一次性批准，自己先写给对方的直接进入
- 规则与设置以版本化 JSON 存储在邮箱的 ohmail/_meta 文件夹，随邮箱迁移
- 可选 AI 建议/草稿：桌面端用 Anthropic/OpenAI/OpenCode key 或 Ollama 本地模型，自动归档默认关闭
- 识别跟踪像素默认拦截；伪装成公司的来信直接进 Spam（非 AI 判定）

## 适用场景

- 自托管一套连接现有 IMAP 邮箱的隐私邮件客户端
- 对陌生发件人做逐个批准的收件筛查
- 用本地模型对邮件生成建议和草稿，而非云 AI
- 在邮件内保存整理规则并在多设备间携带

## 场景标签

 · 领域:效率/邮件工具

## 证据(README 行号)

> L26: |ohmail Cloud|Your own server|Desktop app|
> L91: - **AI only if you want it.** Standalone Desktop uses your own Anthropic, OpenAI or OpenCode Go key, or a local mod
> L5:  On your own mailboxes. &nbsp;AI accelerated if&nbsp;you&nbsp;want&nbsp;it. On &nbsp;Linux, &nbsp;macOS, &nbsp;Windo

## 星数曲线

```mermaid
xychart-beta
    title "trafficflowhq/ohmail 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-27", "2026-12-10", "2026-12-12", "2026-12-18"]
    y-axis "stars" 94 --> 99
    line [95, 96, 97, 98, 98]
```

2026-11-19 95 → 2026-12-18 98（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2ebe183da3c8` · [字段定义](../../DATASET.md)*
