# enapt/SwarmLLM

⭐ 103 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 组织维护

**本地运行开源聊天模型并联网协同跑大模型的应用**

以 Rust 编写的免费应用：在本机用开源模型提供 ChatGPT 式聊天界面（浏览器访问 localhost:8800），模型格式为 GGUF，来自 Hugging Face；单机放不下的模型由多台设备通过 libp2p 组网接力分层推理（类似 BitTorrent 的分工思路）。提供 OpenAI 与 Anthropic 兼容 API，可接入 Claude Code、Continue、Home Assistant 等既有工具。提供 Windows/macOS/Linux 安装包、.deb/.rpm 与 Docker 镜像，应用自动更新，落后两个版本会被断开 swarm。无账号、无订阅、无加密货币机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型按层切分、多机互联网接力推理（libp2p，无中心服务器）
- 提供 OpenAI/Anthropic 兼容 API，可接入既有 agent 与编码工具
- 提供安装包、.deb/.rpm、Docker 镜像，支持自动更新与 21 种语言界面
- 模型分片在到达与启动时校验，坏副本被替换

## 适用场景

- 在本机私有运行聊天助手，对话不出本机
- 把 Claude Code/Continue 等编码工具指向本地开源模型免按 token 计费
- 多台家庭/办公设备组网共同运行 27B–70B 模型
- 用旧电脑（仅 CPU）为 swarm 贡献算力

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L12: SwarmLLM is a free app that gives you a ChatGPT-style assistant running on
> L102: `ghcr.io/enapt/swarmllm:latest` (`:latest-cuda` for an NVIDIA card), and
> L125:  or Anthropic's API — chat apps, agent frameworks, Home Assistant, OpenClaw —

## 星数曲线

```mermaid
xychart-beta
    title "enapt/SwarmLLM 星数(近 16 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 86 --> 103
    line [87, 88, 90, 91, 93, 94, 95, 96, 98, 97, 98, 99, 100, 101, 102, 102]
```

2026-11-17 87 → 2026-12-16 102（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `34a82a95e14e` · [字段定义](../../DATASET.md)*
