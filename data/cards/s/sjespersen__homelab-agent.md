# sjespersen/homelab-agent

⭐ 31 · Shell · MIT · 推送 2026-12-13 · [GitHub](https://github.com/sjespersen/homelab-agent) · 个人维护

**把一台二手迷你 PC/GPU 服务器装成自托管 AI agent 与本地模型栈**

一个以代码形式定义的家庭实验室仓库：一条 git clone + setup.sh 命令把 Ubuntu Server 部署为始终在线的 agent 服务器（Hermes、n8n、Pi-hole、监控、Tailscale、加密备份），可选的第二个 GPU 栈用 llama.cpp/Ollama/Strata/SwarmUI 本地运行 Qwen 模型与图像生成，统一暴露为 OpenAI 兼容 API 与切换页面。镜像按 digest 固定，支持多服务器配置、月度更新与回滚；文档注明这是家庭实验室而非加固的生产配置。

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

- 一条 setup.sh 命令从全新 Ubuntu Server 部署整套栈
- 本地模型经统一 OpenAI 兼容 API 供 agent 使用，也可回落云端账号
- 镜像按 digest 固定，更新可回滚，数据每晚 restic 加密备份
- 模块化：仅启用所需服务，Caddy 统一分发 *.home.arpa 域名

## 适用场景

- 让 agent 走本地模型以减少对云 API 的依赖
- 用一台低功耗旧 PC 全天候跑 Telegram/WhatsApp 机器人
- 自托管 DNS 去广告、监控与加密备份的组合方案

## 场景标签

`工作流自动化` `图像生成` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L9: Qwen3.8-Flash-Next, image generation, Ollama for the web chat) behind one OpenAI-compatible
> L28: Everything is code: a fresh Ubuntu Server becomes this setup with one command, and a dead box
> L60:    git clone https://github.com/sjespersen/homelab-agent && cd homelab-agent

## 星数曲线

```mermaid
xychart-beta
    title "sjespersen/homelab-agent 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-07", "2026-12-24"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-11-25 29 → 2026-12-24 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b4e798428863` · [字段定义](../../DATASET.md)*
