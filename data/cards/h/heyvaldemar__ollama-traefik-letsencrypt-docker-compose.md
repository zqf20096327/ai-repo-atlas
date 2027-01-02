# heyvaldemar/ollama-traefik-letsencrypt-docker-compose

⭐ 25 · Shell · MIT · 推送 2027-01-01 · [GitHub](https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose) · [官网](https://www.heyvaldemar.com) · 个人维护

**一条命令部署带 HTTPS 的自托管 Ollama 聊天与 API 服务**

部署模板仓库（非自定义镜像），编排 Traefik、Ollama、Open WebUI 三个上游镜像：Traefik 自动完成 Let's Encrypt TLS 签发与续期，Open WebUI 提供多用户聊天界面，模型按 .env 可配置列表在首次启动时自动下载。镜像按 sha256 digest 锁定，CI 每次推送验证部署、每周检查 pin 新鲜度，发布资产附 Sigstore 签名与 SLSA 溯源。Ollama API 默认不暴露主机端口，2.0 起外部访问需 opt-in 并经 basic auth 保护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Traefik 自动签发并续期 Let's Encrypt 证书，HTTP→HTTPS 重定向
- 三个上游镜像按 sha256 digest 锁定，CI 验证部署与 pin 新鲜度
- Ollama API 默认不在主机端口，外部路由 opt-in 且 basic auth 保护
- 发布提供 keyless Sigstore 签名与 SLSA 构建溯源文件

## 适用场景

- 在自己服务器上搭建提示词与历史不出网的私有聊天服务
- 开启带 basic auth 的 HTTPS LLM API 后端供开发调用
- 团队共用一台 GPU 服务器通过 Open WebUI 账号访问模型

## 场景标签

`聊天机器人` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L1: # Ollama + Open WebUI + Traefik + Let's Encrypt on Docker Compose
> L22: Three moving parts (Traefik + Ollama + Open WebUI). No Kubernetes prerequisites, no manual certificate management.
> L128: This repository is a deployment template, not a custom Docker image. It orchestrates three upstream images:

## 星数曲线

```mermaid
xychart-beta
    title "heyvaldemar/ollama-traefik-letsencrypt-docker-compose 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-21", "2027-01-02"]
    y-axis "stars" 24 --> 27
    line [26, 25, 25]
```

2026-12-04 26 → 2027-01-02 25（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0aebce30ce6f` · [字段定义](../../DATASET.md)*
