# svviitzerland/nginr

⭐ 53 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/svviitzerland/nginr) · [官网](https://svviitzerland.github.io/nginr/) · 组织维护

**为站点与应用提供网页服务、反向代理、负载均衡和 AI 网关的一体化服务器**

用 Rust 编写的网络服务器，将静态文件服务、反向代理、负载均衡、自动 HTTPS、防火墙与 AI 网关合并为单一程序。AI 网关通过一条配置对外暴露 Claude、GPT、Gemini、Ollama 等模型，生成应用访问密钥，真实密钥保留在服务器端不外发；某模型不可用时自动切换到下一个模型。提供 shell 脚本与 Docker 安装方式，支持通过容器标签在 Docker/Kubernetes 中上线应用，附带浏览器管理界面（插件形式）。Kubernetes、Swarm、Nomad、隧道、通知、egress 代理与插件标注为实验性，配置方式可能变动。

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

- AI 网关：单一地址接入 Claude、GPT、Gemini、Ollama 等模型，应用密钥与真实密钥分离
- 自动 HTTPS 证书签发与续期，配置变更与更新无停机
- 负载均衡含健康检查、重试与粘性会话；反向代理支持 HTTP/3、WebSocket、TCP、UDP
- nginx 配置可通过 nginr adapt 转换，Caddyfile 大部分可直接运行

## 适用场景

- 用一个入口地址统一代理多个 LLM 提供商并给应用分发密钥
- 托管静态站点与单页应用并自动获得 HTTPS 证书
- 通过容器标签把 Docker/Kubernetes 服务上线并做负载分发
- 从 nginx/Caddy 迁移现有反向代理配置

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L35: - **AI gateway** with one address for Claude, GPT, Gemini, Ollama and others
> L96: nginr ai add anthropic      # asks for your key and keeps it encrypted

## 星数曲线

```mermaid
xychart-beta
    title "svviitzerland/nginr 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 47 --> 54
    line [48, 52, 53, 53]
```

2026-12-26 48 → 2026-12-30 53（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5e0891e22b2e` · [字段定义](../../DATASET.md)*
