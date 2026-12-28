# svviitzerland/nginr

⭐ 53 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/svviitzerland/nginr) · [官网](https://svviitzerland.github.io/nginr/) · 个人维护

**给 Web 与 AI 应用提供 HTTPS 反代和统一模型网关的 Rust 服务器**

用 Rust 编写的单二进制 Web 服务器/反向代理/负载均衡器/AI 网关。Web 侧提供自动 HTTPS、HTTP/2、HTTP/3、WebSockets、缓存、限流与内置 WAF；AI 侧提供统一入口地址、按应用生成密钥、真实密钥服务端加密保存、模型间互转与故障转移，应用保留原 OpenAI SDK 即可接入。安装提供 shell 脚本，Docker/Kubernetes/systemd 见安装指南；提供 Web 界面插件与 nginx.conf 转换、Caddyfile 迁移等并行运行方案。README 自述项目尚年轻，部分功能为 experimental 并列出尚未实现的能力。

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

- 一个地址代理 Claude、GPT、Ollama 等模型，按应用生成密钥并加密保存真实密钥
- 单模型不可用时自动切换到下一个模型
- 容器打一行标签即可被发现并签发证书（Docker/Swarm/Nomad/Kubernetes）
- 内置 WAF、失败封禁、限流与响应缓存

## 适用场景

- 把多个 AI 模型放到一个统一入口并给每个应用分发限额密钥
- 为站点自动配置 HTTPS 证书与续期
- 从 nginx/Caddy 迁移时先并行运行逐步切换

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A web server, reverse proxy, load balancer and AI gateway in Rust.
> L43: * **One door for AI, from LiteLLM and agentgateway:** one address for all models, a key for each app, and the next 
> L104: export OPENAI_BASE_URL=https://ai.example.com/v1

## 星数曲线

```mermaid
xychart-beta
    title "svviitzerland/nginr 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 47 --> 54
    line [48, 52, 53]
```

2026-12-26 48 → 2026-12-28 53（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `24c799ea6e3d` · [字段定义](../../DATASET.md)*
