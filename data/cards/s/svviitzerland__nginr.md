# svviitzerland/nginr

⭐ 48 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/svviitzerland/nginr) · [官网](https://svviitzerland.github.io/nginr/) · 个人维护

**给开发者的 Rust Web 服务器与 AI 网关：反代、负载均衡和 LLM 统一接入**

Rust 编写的单二进制 Web 服务器、反向代理、负载均衡器与 AI 网关。Web 侧提供自动 HTTPS、HTTP/2/3、WebSockets、gzip 缓存、WAF 与频率封禁；AI 侧可将 Anthropic、Ollama 等后端挂到同一地址，按应用签发密钥、跨模型互转并在故障时切换。安装用一条 curl 脚本，另有 Docker/systemd 方式；提供 Web 管理界面（插件）与 nginx.conf 转换工具，README 声明项目尚年轻并列出未支持功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制覆盖 Web 服务、反代、负载均衡与 AI 网关
- AI 网关按应用生成密钥，OpenAI 应用可改用 Claude 等后端
- 内置 WAF、重复失败封禁与默认安全设置
- 提供 nginx.conf 转换与 Caddyfile 迁移路径

## 适用场景

- 把多个站点与多个 LLM 后端统一挂在一个网关后面
- 为应用分发受限的 LLM 密钥而不暴露真实厂商密钥
- 在现有 nginx/Caddy 旁路并行试运行后切换

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A web server, reverse proxy, load balancer and AI gateway in Rust.
> L81: The word `ai` is all you write. Then add your models and generate a key for each app.
> L96: The real keys stay on the server, and each app gets its own, with a limit if you want one. An app made for OpenAI c


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3b65d8fd231a` · [字段定义](../../DATASET.md)*
