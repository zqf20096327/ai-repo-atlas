# bkd3sign/kleinanzeigen-bot-ui

⭐ 23 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/bkd3sign/kleinanzeigen-bot-ui) · 个人维护

**kleinanzeigen-bot 的自托管 Web 界面，管理广告与 AI 消息**

面向 kleinanzeigen-bot 的自托管 Web 界面：在手机优先的 PWA 中创建/编辑广告（YAML 存储）、通过任务队列运行全部 bot 命令并查看实时日志，提供定时任务、仪表盘分析（浏览量、成交额、降价统计）与消息收件箱。AI 部分包括从照片或一句话生成广告标题/描述/分类/价格，以及经 OpenRouter 的自动或人工审核回复。部署以 Docker 预构建镜像为主，也可从源码构建或用 install.sh 安装；凭据明文存于 config.yaml，面向可信内网环境。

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

- 从一句话提示或照片生成广告标题、描述、分类、属性与价格（OpenRouter）
- 任务队列运行全部 bot 命令，支持实时日志与 cron 定时任务
- AI 回复消息支持四种模式：关闭/外出留言/人工审核/自动
- 多用户角色、工作区隔离与可定制组件仪表盘

## 适用场景

- 在手机上创建和管理 kleinanzeigen.de 广告并批量发布/修改
- 外出时让 AI 自动或经审核回复买家消息
- 在仪表盘跟踪浏览量、收藏、降价与预计成交额
- 用定时任务周期性重新发布广告并自动降价

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **A self-hosted web interface for kleinanzeigen-bot**
> L64: - **AI ad generation** — From a one-line prompt or photos: title, description, category, attributes, shipping and p
> L101: - **AI replies** — Automatic or with review (OpenRouter); edit, approve or reject before sending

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c5ecee3340c6` · [字段定义](../../DATASET.md)*
