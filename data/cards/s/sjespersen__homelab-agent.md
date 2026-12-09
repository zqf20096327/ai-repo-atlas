# sjespersen/homelab-agent

⭐ 31 · Shell · MIT · 推送 2026-10-31 · [GitHub](https://github.com/sjespersen/homelab-agent) · 个人维护

**为家庭服务器提供 AI agent 与本地模型服务的一键部署代码**

以配置即代码方式部署家用服务器：基础栈在任意 x86-64 PC 上运行 Hermes agent（Telegram/WhatsApp 聊天、编码并推送 GitHub）、n8n 工作流、Pi-hole DNS、Uptime Kuma 监控、Beszel、Tailscale 与 restic 加密备份；可选 ai 模块在 NVIDIA GPU 上经 llama.cpp/Strata/Ollama 以 OpenAI 兼容 API 本地服务 Qwen 模型与图像生成，供 agent 在本地模型与云端账号之间切换。setup.sh 完成安装 Docker、防火墙与 Tailscale，镜像按 digest 固定版本。README 明确说明这是家庭实验环境而非加固的生产配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 setup.sh 命令把全新 Ubuntu Server 变成整套服务栈
- ai 模块经 OpenAI 兼容 API 本地服务 Qwen 模型与图像生成，可切换模型
- 镜像按 digest 固定，可复现部署并支持按月更新与回滚
- 按模块（MODULES）选择启用服务，多服务器各自配置文件

## 适用场景

- 在二手迷你 PC 上搭建 24/7 常驻 AI agent 服务器
- 用带 NVIDIA GPU 的家用机本地运行大模型替代云端调用
- 自托管 DNS 去广告、监控告警与加密备份的组合环境

## 场景标签

`工作流自动化` `图像生成` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L28: Everything is code: a fresh Ubuntu Server becomes this setup with one command, and a dead box
> L23: |Local AI (llama.cpp, Strata, SwarmUI, Open WebUI, Ollama)|`ai.home.arpa`, `<server>:8005`; `swarm.home.arpa`, `<se
> L98: `ai` needs an NVIDIA GPU, so it's only in `MODULES` if you put it there (`setup.sh` suggests

## 星数曲线

```mermaid
xychart-beta
    title "sjespersen/homelab-agent 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-12-03", "2026-12-07", "2026-12-09"]
    y-axis "stars" 27 --> 32
    line [28, 29, 30, 31, 31]
```

2026-11-10 28 → 2026-12-09 31（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `3d3b555b16a7` · [字段定义](../../DATASET.md)*
