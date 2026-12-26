# webmonitor/WebMonitor-Agent

⭐ 10 · Python · NOASSERTION · 推送 2026-11-26 · [GitHub](https://github.com/webmonitor/WebMonitor-Agent) · [官网](https://webagent.ox0pine.cn) · 个人维护 · 中文 README

**对话式配置的自托管公开网页变化监控系统**

自托管的公开网页变化监控工具：用户在对话中描述目标页面与关注条件，助手读取页面、提出采集定义并运行真实预览，需显式点击 Create monitor 后才启动定时检查。技术栈为 Next.js 界面 + FastAPI 服务 + 后台 worker + PostgreSQL + S3 证据存储 + Squid 出口代理，单套 Docker Compose 部署。支持文本、关键词、数值阈值、百分比变化、列表项增删改等规则，检查频率 1 分钟到 24 小时；仅支持无需登录的 http/https 公网页面，采集必须经由捆绑出口代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话描述即可生成采集定义，预览确认后才启动监控
- 多种变化规则：文本/关键词/数值阈值/百分比/列表项，支持连续命中计数
- 保留页面截图与存档作为证据，事件与检查记录关联
- 支持成员账户、通知组收件人授权与邮件/Webhook 投递

## 适用场景

- 监控商品价格或库存页面的数值变化并邮件提醒
- 跟踪公告页新增或删除的列表条目
- 不想手写选择器和 cron 的网页监控部署

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L20: WebMonitor-Agent is a self-hosted change monitor for public web pages. Instead of writing selectors or cron express
> L22: One Docker Compose stack runs the Next.js interface, FastAPI service and background workers, PostgreSQL, S3-compati
> L44: - An OpenAI-compatible Chat Completions endpoint, API key and model name for conversational setup.

## 星数曲线

```mermaid
xychart-beta
    title "webmonitor/WebMonitor-Agent 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-25 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `71ec6e2d04d0` · [字段定义](../../DATASET.md)*
