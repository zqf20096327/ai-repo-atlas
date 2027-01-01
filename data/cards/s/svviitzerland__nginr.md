# svviitzerland/nginr

⭐ 53 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/svviitzerland/nginr) · [官网](https://svviitzerland.github.io/nginr/) · 个人维护

**给开发者的一体化 Web 服务器/反向代理/AI 网关**

用 Rust 编写的 Web 服务器、反向代理、负载均衡与 AI 网关一体化软件。Web 侧提供静态文件与 PHP 服务、HTTP/3 代理、带健康检查与粘性会话的负载均衡、自动签发续期 HTTPS 证书、内置防火墙与限速，并支持通过容器标签接入 Docker/Kubernetes/Swarm/Nomad。AI 侧为 Claude、GPT、Gemini、Ollama 等模型提供统一地址，可生成应用密钥、密钥加密保存于服务器，某模型不可用时由下一个模型应答。提供安装脚本、Docker 镜像与可选 Web 管理界面插件，Kubernetes/Swarm/Nomad 等功能标注为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 网关为 Claude/GPT/Gemini/Ollama 等提供统一地址与降级应答
- 自动 HTTPS 证书签发与续期，配置热更新不停机
- Docker/Kubernetes 一个标签即可上线应用
- nginx 配置可用 nginr adapt 转换，Caddyfile 大多可直接运行

## 适用场景

- 给多个 AI 模型配一个统一入口地址并管理密钥
- 托管静态站点与单页应用并自动获得 HTTPS
- 在 Docker/Kubernetes 中用标签发布应用并分流多副本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Web server, reverse proxy, load balancer and AI gateway. All in one.
> L35: - **AI gateway** with one address for Claude, GPT, Gemini, Ollama and others

## 星数曲线

```mermaid
xychart-beta
    title "svviitzerland/nginr 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01"]
    y-axis "stars" 47 --> 54
    line [48, 52, 53, 53]
```

2026-12-26 48 → 2027-01-01 53（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `97f981bd29fd` · [字段定义](../../DATASET.md)*
