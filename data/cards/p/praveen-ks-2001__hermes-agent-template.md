# praveen-ks-2001/hermes-agent-template

⭐ 332 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/praveen-ks-2001/hermes-agent-template) · [官网](https://railway.com/deploy/hermes-agent-ai?referralCode=QXdhdr) · 个人维护

**在 Railway 一键部署 Hermes Agent 的管理面板模板**

该仓库是 Nous Research 的自主 AI agent「Hermes Agent」的 Railway 部署模板：一个 Starlette Web 服务代理 Hermes 原生界面并提供管理功能，包括网关进程监督（崩溃自动重启）、消息用户配对审批、卷上备份/恢复、重启前自动备份与单一 cookie 登录。部署方式为 Railway 一键按钮或本地 docker build/run。限制：镜像内无本地浏览器，网页浏览需外部云浏览器；备份 zip 不加密且不含外部记忆服务与内嵌 PostgreSQL 数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Web 管理面板：启停/重启 Hermes、日志查看、磁盘与聊天历史检查
- 用户配对审批：新用户发消息需管理员在 People 页批准
- 卷上备份与恢复，升级前自动备份，保留最新三份
- 单登录守护管理面板与 Hermes 界面，Hermes 不直接对外暴露

## 适用场景

- 在 Railway 上托管自己的 Hermes Agent 并通过手机管理
- 控制谁能与我的 Telegram/Discord/WhatsApp 机器人对话
- 定期备份 Hermes 配置、凭据与聊天历史以防数据丢失

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Deploy Hermes Agent on Railway with **Railway setup**: a page for Hermes' status, who can message your bots, backups
> L7: > Hermes Agent is an autonomous AI agent by Nous Research that lives on your server, connects to your messaging chan
> L81: Hermes' Webapp is **never exposed directly** — it binds loopback and is reachable only through the proxy, so one lo

## 星数曲线

```mermaid
xychart-beta
    title "praveen-ks-2001/hermes-agent-template 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 327 --> 333
    line [328, 329, 330, 331, 332, 332]
```

2026-12-02 328 → 2027-01-01 332（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6a9029347df6` · [字段定义](../../DATASET.md)*
