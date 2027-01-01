# reisen7/rabbit-panel

⭐ 14 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/reisen7/rabbit-panel) · [官网](https://reisen7.github.io/rabbit-panel/) · 个人维护 · 中文 README

**面向运维者的轻量级 AI 容器管理面板**

单二进制 Docker 管理面板，内嵌 Vue 3 前端与本地 SQLite 存储，支持多节点 Master/Worker 集群管理、Compose 项目、镜像/网络/卷管理、Web 终端与实时日志、容器异常告警推送（企业微信/钉钉/飞书 Webhook）以及面板内自更新。内置 AI 运维助手：预设 OpenAI、Anthropic、Gemini、Grok、DeepSeek、GLM 等服务商，支持多协议工具调用并带面板内确认保护，可通过微信扫码绑定远程操作。默认 HTTP 3958 端口，支持环境变量配置与自签 HTTPS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制 + 内嵌前端 + SQLite，无需外部数据库
- Master/Worker 架构的多主机集群管理与一键 Web SSH/SFTP
- AI 运维助手：多服务商预设与带确认保护的工具调用
- 容器异常实时告警与 Webhook 预设推送

## 适用场景

- 在单个面板统一管理多台主机的容器与 Compose 项目
- 接入 AI 助手通过对话执行容器运维操作
- 把容器异常告警推送到企业微信/钉钉/飞书群

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: A single-binary Docker management panel with an embedded Vue 3 frontend and local SQLite storage, featuring multi-n
> L24: - **AI Operations Assistant**: Built-in provider presets (OpenAI, Anthropic, Gemini, Grok, DeepSeek, GLM), multi-pr

## 星数曲线

```mermaid
xychart-beta
    title "reisen7/rabbit-panel 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `9150849ad544` · [字段定义](../../DATASET.md)*
