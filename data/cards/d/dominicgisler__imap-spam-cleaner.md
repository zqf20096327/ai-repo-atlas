# dominicgisler/imap-spam-cleaner

⭐ 23 · Go · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/dominicgisler/imap-spam-cleaner) · 个人维护

**自托管 IMAP 邮箱垃圾邮件清理工具**

读取已配置的 IMAP 收件箱邮件，使用所定义的提供方（OpenAI、Ollama、Gemini、TypeSafe、SpamAssassin 或 rspamd）检查邮件内容，按垃圾邮件评分将邮件移动到垃圾邮件文件夹，保持收件箱清洁。以 Docker 镜像形式分发，通过 config.yml 配置邮箱与提供方。文档另见 Documentation 链接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从配置的 IMAP 收件箱加载邮件并检查内容
- 支持多种检查提供方（OpenAI、Ollama、Gemini、SpamAssassin、rspamd 等）
- 按垃圾邮件评分自动将邮件移至垃圾邮件文件夹
- 通过 Docker 运行，config.yml 配置

## 适用场景

- 自动清理自托管邮箱收件箱中的垃圾邮件
- 结合本地 Ollama 或外部 API 判定邮件是否为垃圾邮件

## 场景标签

 · 领域:邮件/效率工具

## 证据(README 行号)

> L19: This application loads mails from configured IMAP inboxes and checks their contents using the defined provider
> L20: (OpenAI, Ollama, Gemini, TypeSafe, SpamAssassin or rspamd).
> L21: Depending on a spam score, the message can be moved to the spam folder, keeping your inbox clean.

## 星数曲线

```mermaid
xychart-beta
    title "dominicgisler/imap-spam-cleaner 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-31"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-12-02 22 → 2026-12-31 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `cb7d78fcd415` · [字段定义](../../DATASET.md)*
