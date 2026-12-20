# heyvaldemar/ollama-traefik-letsencrypt-docker-compose

⭐ 26 · Shell · MIT · 推送 2026-12-19 · [GitHub](https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose) · [官网](https://www.heyvaldemar.com) · 个人维护

**一键部署 Ollama+Open WebUI+Traefik 的 Docker Compose 模板**

以部署模板形式编排三个上游镜像：Ollama 推理运行时、Open WebUI 多用户聊天界面、Traefik 反向代理，通过 Let's Encrypt 自动签发并续期 TLS 证书。首次启动按可配置列表自动下载模型，凭据经 .env 注入；镜像按 sha256 digest 锁定，CI 每次推送做部署验证并每周检查版本新鲜度，发布产物带 Sigstore 签名与 SLSA 出处。2.0 起默认不在主机端口暴露 Ollama API。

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

- Traefik 内置 ACME 自动签发 Let's Encrypt 证书
- 三个上游镜像按 sha256 digest 锁定，CI 验证部署
- Ollama API 默认不占主机端口，外露时走 basic auth
- 发布资产附带 Sigstore 签名与 SLSA 构建出处

## 适用场景

- 在自己的服务器上搭建私有对话服务，数据不出本地
- 给开发团队提供带密码保护的 LLM API 后端
- 一台 GPU 机器供多名团队成员通过账号使用
- 用 docker exec 拉取模型做对比评估

## 场景标签

`聊天机器人` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L1: # Ollama + Open WebUI + Traefik + Let's Encrypt on Docker Compose
> L22: Three moving parts (Traefik + Ollama + Open WebUI). No Kubernetes prerequisites, no manual certificate management.
> L128: This repository is a deployment template, not a custom Docker image. It orchestrates three upstream images:

## 星数曲线

```mermaid
xychart-beta
    title "heyvaldemar/ollama-traefik-letsencrypt-docker-compose 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-21 26 → 2026-12-20 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `dc987f6f3e0d` · [字段定义](../../DATASET.md)*
