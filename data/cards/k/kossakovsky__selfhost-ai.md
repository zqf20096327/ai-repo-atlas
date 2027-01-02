# kossakovsky/selfhost-ai

⭐ 980 · Shell · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/kossakovsky/selfhost-ai) · [官网](https://github.com/kossakovsky/selfhost-ai#readme) · 个人维护

**一条命令在自有服务器部署 30+ 自托管 AI 工具栈**

基于 Docker Compose 的自托管 AI 套件安装器：通过交互式向导选择服务（n8n、Ollama、Open WebUI、Dify、Flowise、Qdrant、ComfyUI、Supabase、Grafana 等），自动生成密钥，经 Caddy 反向代理提供自动 HTTPS，并内置 Prometheus/Grafana 监控与 Authelia 双因素登录。要求 Ubuntu 24.04 LTS 的公网 VPS、域名与通配符 DNS 记录；不支持家用服务器与 localhost。以 Apache 2.0 许可发布，安装器会自动安装 Docker 并配置防火墙。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令安装 30+ AI/自动化工具，交互式向导选择服务并生成密钥
- Ollama 本地运行 LLM，支持 CPU、NVIDIA/AMD GPU 及多 GPU
- Caddy 自动 HTTPS + 可选 Cloudflare Tunnel 与 Authelia 双因素登录
- make 命令集覆盖更新、日志、诊断（make doctor）与备份导入

## 适用场景

- 在自有 VPS 上搭建私有 AI 工作台与本地 LLM 聊天
- 用 n8n 搭建自动化工作流替代 Zapier/Make
- 部署 RAG 与向量数据库栈管理自己的知识库
- 集中监控与运维多个自托管服务

## 场景标签

`工作流自动化` `RAG` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L8: **Deploy 30+ open-source AI and automation tools on your own server with a single command.** Selfhost AI is a Docker
> L22: - **One-command install**: an interactive wizard, generated secrets and no manual configuration

## 星数曲线

```mermaid
xychart-beta
    title "kossakovsky/selfhost-ai 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 966 --> 982
    line [967, 968, 970, 971, 972, 974, 976, 977, 978, 979, 977, 978, 979, 980, 981, 980, 980]
```

2026-12-04 967 → 2027-01-02 980（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d8adb82c5a74` · [字段定义](../../DATASET.md)*
