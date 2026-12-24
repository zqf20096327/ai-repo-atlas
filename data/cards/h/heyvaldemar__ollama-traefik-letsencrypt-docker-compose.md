# heyvaldemar/ollama-traefik-letsencrypt-docker-compose

⭐ 25 · Shell · MIT · 推送 2026-12-24 · [GitHub](https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose) · [官网](https://www.heyvaldemar.com) · 个人维护

**用 Docker Compose 部署带 TLS 的 Ollama 与 Open WebUI 私有部署模板**

一个部署模板仓库而非自定义镜像：通过 Docker Compose 编排 Traefik、Ollama、Open WebUI 三个上游镜像，提供 Let's Encrypt TLS 证书自动签发、HTTP→HTTPS 重定向、首次启动自动下载配置列表中的模型、镜像按 sha256 摘要锁定，以及带健康检查的服务编排。Ollama API 默认不暴露主机端口，外部访问需启用基础认证路由。另提供 update.sh 更新脚本与 Sigstore/SLSA 签名验证的发布产物。要求 Linux 服务器、公网 IP、域名 A 记录及 Docker Engine 24+。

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

- Traefik 自动签发并续期 Let's Encrypt TLS-ALPN 证书
- 三个上游镜像均按 tag@sha256 摘要锁定，CI 每日检查 pin 新鲜度
- Ollama API 默认不占主机端口，外部路由需基础认证保护
- 发布产物带 Sigstore 无密钥签名与 SLSA 构建溯源，可用 cosign 验证

## 适用场景

- 在自己的服务器上搭建私有化本地模型对话服务
- 为开发团队提供带基础认证的 LLM API 后端
- 用一台 GPU 服务器给多名团队成员提供推理账号
- 拉取并对比多个本地模型做评估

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
    x-axis ["2026-11-25", "2026-12-21", "2026-12-24"]
    y-axis "stars" 24 --> 27
    line [26, 25, 25]
```

2026-11-25 26 → 2026-12-24 25（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c38623d306cc` · [字段定义](../../DATASET.md)*
