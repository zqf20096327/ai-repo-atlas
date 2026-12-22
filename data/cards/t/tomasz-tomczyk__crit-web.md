# tomasz-tomczyk/crit-web

⭐ 39 · Elixir · MIT · 推送 2026-12-19 · [GitHub](https://github.com/tomasz-tomczyk/crit-web) · [官网](https://crit.md) · 个人维护

**为 crit CLI 提供托管分享评论的 Web 服务**

crit-web 是本地优先 CLI 工具 Crit 的托管分享目标：用户在本地用 crit 审阅 AI agent 输出并添加行内评论，点击 Share 后审阅内容上传至此服务并生成公开链接，接收者无需安装即可查看完整审阅页面，支持行内评论、键盘导航与主题切换。审阅内容闲置 30 天后自动过期，可从 CLI 取消发布。README 面向需要自建实例或参与开发的用户，提供 Docker 与 Docker Compose 两种自托管方式（需 PostgreSQL 17+），并支持服务账号供 agent/CI 调用 API、webhook 回调与邮件通知。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 一键 Share 生成公开链接，接收者免安装查看审阅
- 服务账号与 scoped token 支持 agent/CI 无人工登录调用 API
- 支持 Comment/Approve/Request changes 三种审阅裁决，agent 可轮询响应状态
- Docker/Docker Compose 自托管，带 webhook 与 SMTP 通知配置

## 适用场景

- 自托管一个分享 AI agent 代码审阅的公开页面
- 让 CI 或 agent 通过服务账号上传与轮询审阅结果
- 通过 webhook 接收审阅回复通知并集成到团队流程

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: The hosted share target for Crit - a local-first CLI for reviewing AI agent output with inline comments.
> L31: A service account lets an agent or a CI job use the API without a person's
> L66: Crit Web can be self-hosted with Docker. You need PostgreSQL 17+.

## 星数曲线

```mermaid
xychart-beta
    title "tomasz-tomczyk/crit-web 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-21", "2026-12-22"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-11-23 38 → 2026-12-22 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `05e650ba9916` · [字段定义](../../DATASET.md)*
