# dominicgisler/imap-spam-cleaner

⭐ 23 · Go · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/dominicgisler/imap-spam-cleaner) · 个人维护

**自托管邮件清理工具：用 AI 检测并整理 IMAP 收件箱垃圾邮件**

读取配置的 IMAP 收件箱，将邮件内容交给用户指定的检测方（OpenAI、Ollama、Gemini、SpamAssassin、rspamd 等）评分，按垃圾邮件分值将邮件移动到垃圾邮件文件夹以保持收件箱整洁。以 Docker 镜像形式分发，通过 config.yml 配置收件箱与检测方，支持自托管部署。README 指引详细文档获取更多信息。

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

- 支持 OpenAI、Ollama、Gemini、SpamAssassin、rspamd 等多种检测方式
- 按垃圾分值自动将邮件移入垃圾邮件文件夹
- Docker 单命令运行，通过 config.yml 配置

## 适用场景

- 自动清理自托管邮箱收件箱中的垃圾邮件
- 搭配本地 Ollama 做不依赖外部 API 的邮件过滤

## 场景标签

 · 领域:邮件/效率工具

## 证据(README 行号)

> L19: This application loads mails from configured IMAP inboxes and checks their contents using the defined provider
> L20: (OpenAI, Ollama, Gemini, TypeSafe, SpamAssassin or rspamd).

## 星数曲线

```mermaid
xychart-beta
    title "dominicgisler/imap-spam-cleaner 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-04", "2026-12-20"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-21 21 → 2026-12-20 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `17fe9f4d9ea3` · [字段定义](../../DATASET.md)*
