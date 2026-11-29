# praveen-ks-2001/hermes-agent-template

⭐ 328 · Python · 推送 2026-11-28 · [GitHub](https://github.com/praveen-ks-2001/hermes-agent-template) · [官网](https://railway.com/deploy/hermes-agent-ai?referralCode=QXdhdr) · 个人维护

**Railway 一键部署 Hermes Agent 的管理面板模板**

面向想把 Nous Research 的 Hermes Agent 部署到自己服务器的用户，提供 Railway 一键部署模板与 Web 管理后台。功能包括：通过 /setup 向导以表单方式配置 LLM provider、消息渠道与工具集成而无需编辑配置文件；在浏览器中启动/停止/重启 Hermes 网关并自动拉起崩溃进程；审批或拒绝消息用户的配对请求；备份/恢复 Hermes 主目录数据 zip。原生 Hermes UI 通过代理挂在同一登录之后，宿主仪表盘不直接暴露。Hermes 版本在 Dockerfile 中固定，升级需使用匹配的模板发布分支。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键 Railway 部署 + 表单式 Setup 向导，无需编辑配置文件
- 网关进程监督：浏览器启停/重启，崩溃自动拉起
- cookie 登录统一覆盖 Setup 向导与代理的 Hermes 原生 UI
- 备份/恢复 Hermes 主目录数据（下载窗口 6 小时，zip 未加密）

## 适用场景

- 在自己的 Railway 实例上部署 Hermes Agent 并通过消息渠道对话
- 用 Web 面板管理 provider、模型与 Telegram/Discord 等渠道接入
- 为部署实例做定期备份并在重部署前下载数据

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Deploy Hermes Agent on Railway with a web-based admin dashboard for configuration, gateway management, and user pair
> L7: > Hermes Agent is an autonomous AI agent by Nous Research that lives on your server, connects to your messaging chan
> L18: - **Gateway Management** — start, stop, restart the Hermes gateway from the browser, with automatic restart if it c

## 星数曲线

```mermaid
xychart-beta
    title "praveen-ks-2001/hermes-agent-template 星数(近 11 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-20", "2026-11-29"]
    y-axis "stars" 322 --> 330
    line [323, 324, 325, 326, 323, 325, 326, 328, 329, 328, 328]
```

2026-10-27 323 → 2026-11-29 328（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `27226f10e119` · [字段定义](../../DATASET.md)*
