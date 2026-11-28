# trafficflowhq/ohmail

⭐ 96 · TypeScript · AGPL-3.0 · 推送 2026-11-27 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**面向个人用户的同意优先 IMAP 邮件客户端，AI 筛选可选**

基于用户已有 IMAP 邮箱运行的邮件与日历客户端：首次来信者需用户逐地址或域名放行，新闻通讯、订单与发票自动归入独立列表；归档为真实 IMAP 移动，规则存于邮箱内的版本化 JSON，可跨桌面/Cloud/自建服务器迁移。桌面版支持接入 Anthropic/OpenAI 密钥或本地 Ollama 模型做可选的建议与草稿，默认关闭自动分类。提供桌面安装包、手机应用与 Docker Compose 自托管服务器，含搜索、快捷键、追踪像素拦截等机制，不发送使用遥测。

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

- Screener 机制：首次来信者需用户决定放行，规则存于邮箱内
- AI 建议与草稿为可选：桌面端可用 Anthropic/OpenAI/OpenCode 密钥或本地 Ollama 模型
- 自托管 Docker Compose 部署，邮箱为唯一数据源，无共享数据库
- 默认拦截已识别的追踪像素，发送无使用遥测

## 适用场景

- 在自有 IMAP 邮箱上实现同意优先的来信筛选
- 自托管一套可连接 iCloud/CalDAV 的邮件与日历服务
- 用本地模型做邮件分类与草稿，数据不出本机

## 场景标签

 · 领域:邮件/隐私工具

## 证据(README 行号)

> L81: - **AI only if you want it.** Standalone Desktop uses your own Anthropic, OpenAI or OpenCode Go key, or a local mod
> L100: ## Install
> L156: Read CONTRIBUTING.md first. Every change is a pull request with a DCO sign-off (`git commit -s`) and a `changelog.

## 星数曲线

```mermaid
xychart-beta
    title "trafficflowhq/ohmail 星数(近 13 点)"
    x-axis ["2026-10-26", "2026-10-28", "2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-27", "2026-11-28"]
    y-axis "stars" 86 --> 97
    line [88, 87, 88, 87, 88, 92, 93, 94, 93, 94, 95, 96, 96]
```

2026-10-26 88 → 2026-11-28 96（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `d1057842368f` · [字段定义](../../DATASET.md)*
