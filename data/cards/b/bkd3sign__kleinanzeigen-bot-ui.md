# bkd3sign/kleinanzeigen-bot-ui

⭐ 23 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/bkd3sign/kleinanzeigen-bot-ui) · 个人维护

**kleinanzeigen-bot 的自托管 Web 管理面板，含 AI 生成与消息回复**

为 kleinanzeigen-bot 提供的 Next.js 自托管 Web 界面：以手机优先的 PWA 形式管理广告（YAML 文件、批量操作、582 个类目选择器）、通过任务队列运行全部 bot 命令并查看实时日志、设置从每小时到 cron 的定时任务，仪表盘展示浏览量、收藏与销售价值。AI 部分：从照片或一行提示生成广告标题、描述、类目与价格；基于 OpenRouter 的自动消息回复（支持人工审核模式）。Docker 部署，凭证明文存于 config.yaml，设计面向可信内网环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机优先 PWA：锁屏通知、离线草稿、相机拍照发广告
- AI 从一行提示或照片生成标题、描述、类目、属性与价格
- 任务队列运行全部 bot 命令，支持实时日志、MFA 输入与 VNC 实况
- AI 消息回复经 OpenRouter，支持审核/自动/离开备注四种模式

## 适用场景

- 在手机上集中管理 kleinanzeigen.de 的广告发布与 repost
- 外出时让 AI 自动回复买家消息并人工审核后再发送
- 用仪表盘跟踪浏览量、收藏、降价与销售价值
- 按 cron 定时自动发布与降价，遵守免费发布额度

## 场景标签

`AI 写作` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **A self-hosted web interface for kleinanzeigen-bot**
> L7: Create and edit your ads in a phone-first web app, and let AI write the title, description, category and price from 
> L63: - **AI ad generation** — From a one-line prompt or photos: title, description, category, attributes, shipping and p

## 星数曲线

```mermaid
xychart-beta
    title "bkd3sign/kleinanzeigen-bot-ui 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-14", "2026-12-19", "2026-12-25"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-26 20 → 2026-12-25 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9bc89c7cde47` · [字段定义](../../DATASET.md)*
