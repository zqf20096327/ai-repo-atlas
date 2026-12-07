# enapt/SwarmLLM

⭐ 98 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 组织维护

**本地运行开源聊天模型并提供分布式协作推理的桌面应用**

Rust 编写的免费开源应用（1.90+），在本地电脑运行 GGUF 开源模型并通过浏览器提供 ChatGPT 风格聊天界面；模型过大时，多台运行本应用的电脑经互联网组成 swarm，按模型层切分接力推理。提供 OpenAI/Anthropic 兼容 API，无账号、无加密货币、自动更新（落后两个版本即被断开）。提供 Windows/macOS/Linux 安装包、deb/rpm 与 Docker 镜像，内置 21 种语言界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多机按模型层切分的分布式推理（无中心服务器，libp2p 发现）
- OpenAI 与 Anthropic 兼容 API，可接入 Claude Code/Continue/Cline 等编码工具
- 模型分片校验机制，坏副本被检测并替换
- CPU-only 模式可运行，无需显卡

## 适用场景

- 在本机离线运行开源模型做私人助手，对话不出本机
- 为编码工具接入无按 token 计费的开源模型
- 用多台设备协作运行单机装不下的 27B–70B 模型
- 家庭/办公室局域网内设备自动组队共享算力

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L12: SwarmLLM is a free app that gives you a ChatGPT-style assistant running on
> L111: - **A free coding assistant.** Point Claude Code, Continue, Cline or another
> L139: An AI model is built from a stack of layers. SwarmLLM cuts a model into parts,

## 星数曲线

```mermaid
xychart-beta
    title "enapt/SwarmLLM 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 59 --> 101
    line [62, 82, 84, 85, 86, 87, 88, 90, 91, 93, 94, 95, 96, 98]
```

2026-11-07 62 → 2026-12-07 98（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `24c0999ecc3f` · [字段定义](../../DATASET.md)*
