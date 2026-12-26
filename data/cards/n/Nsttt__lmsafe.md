# Nsttt/lmsafe

⭐ 8 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Nsttt/lmsafe) · [官网](https://lmsafe.nstlopez.com) · 个人维护

**自托管 Hugging Face 模型与数据集归档仓库：浏览、下载、校验并保持更新**

以 TypeScript monorepo 实现的自托管服务：提供类似 huggingface.co 的浏览界面（按任务/库/模态过滤），支持整库或挑选部分文件归档到本地磁盘（stores），逐字节校验（SHA-256/git blob hash），每 12 小时检查上游变更并仅下载差异文件。下载引擎支持并行 range 请求、断点续传与任务队列管理；通过 OpenID Connect 或密码登录；对外提供 MCP 端点供 agent 客户端操作，并在 /hf 暴露只读 Hub 镜像供 HF_ENDPOINT 指向。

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

- 断点续传下载引擎：暂停、断连、服务重启后从磁盘字节续传
- SHA-256/git blob 校验，损坏文件自动重下载一次
- 本地 /hf 只读 Hub 镜像，配合 HF_ENDPOINT 供 huggingface_hub、vLLM 等局域网拉取
- MCP 端点支持 Claude Code 等 MCP 客户端搜索与归档

## 适用场景

- 在局域网/NAS 上维护模型权重的本地归档并跟踪上游更新
- 通过 HF_ENDPOINT 让训练或推理工具从内网镜像拉取已归档权重
- 用 MCP 客户端以 agent 方式管理模型归档任务

## 场景标签

 · 领域:模型管理/自托管基础设施

## 证据(README 行号)

> L3: A self-hosted safe for Hugging Face models and datasets. Browse the Hub the way you
> L65: **Agents can drive it too.** LMSafe serves a Model Context Protocol
> L70: **Serve archived repos as a local Hub mirror.** LMSafe exposes a read-only Hugging Face Hub

## 星数曲线

```mermaid
xychart-beta
    title "Nsttt/lmsafe 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-21 6 → 2026-12-26 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `c5f38318c90d` · [字段定义](../../DATASET.md)*
