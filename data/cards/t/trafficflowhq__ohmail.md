# trafficflowhq/ohmail

⭐ 96 · TypeScript · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**基于现有 IMAP 邮箱的 consent-first 邮件客户端，AI 分拣可选**

连接用户已有的 Gmail、iCloud、Fastmail、Microsoft 365 及任意 IMAP 邮箱的邮件客户端。核心机制是 Screener：首次来信者需用户按地址或域名批准；另提供新闻组/收据分类、对话式收件箱、即输即搜、键盘快捷键、追踪像素默认拦截、一键退订。所有归档通过真实 IMAP 移动完成，规则存储在邮箱内的 JSON 消息中。AI 建议/草稿为可选项，默认关闭，支持本地模型。AGPL-3.0，桌面端未代码签名需首次手动批准。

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

- Screener 机制：首次来信需按地址或域名批准一次
- 支持自配 Anthropic、OpenAI、OpenCode Go 密钥或经 Ollama 使用本地模型
- 归档为真实 IMAP 移动，规则以版本化 JSON 存于邮箱内
- 追踪像素默认拦截，无使用遥测

## 适用场景

- 在自有 IMAP 邮箱上实现首次来信筛选分拣
- 自托管服务器运行整套邮件与日历服务
- 需要本地模型处理邮件、不上传云端的使用场景

## 场景标签

 · 领域:效率/邮件工具

## 证据(README 行号)

> L3:  Consent-first, automated mail. and calendar.
> L81: - **AI only if you want it.** Standalone Desktop uses your own Anthropic, OpenAI or OpenCode Go key, or a local mod

## 星数曲线

```mermaid
xychart-beta
    title "trafficflowhq/ohmail 星数(近 13 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-27", "2026-11-29"]
    y-axis "stars" 86 --> 97
    line [88, 87, 88, 87, 88, 92, 93, 94, 93, 94, 95, 96, 96]
```

2026-10-27 88 → 2026-11-29 96（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `65e9048b9cea` · [字段定义](../../DATASET.md)*
