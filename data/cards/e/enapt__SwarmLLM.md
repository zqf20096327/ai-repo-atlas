# enapt/SwarmLLM

⭐ 93 · Rust · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 组织维护

**在自己电脑上运行本地 AI 聊天模型，并可多机协作运行大模型**

基于 Rust（1.90+）的免费开源应用：在本地以聊天界面运行开源模型（来自 Meta、Google、Alibaba、Mistral 等），模型以层为单位切分，多台计算机经互联网接力协作运行单机放不下的大模型；无中心服务器，节点通过 libp2p 相互发现，模型分片到达时校验。提供 OpenAI 与 Anthropic 兼容 API，可接入 Claude Code、Home Assistant 等工具。以预编译二进制、.deb/.rpm 包与 Docker 镜像分发，应用自动更新，落后两个以上版本会被断开 swarm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型按层切分多机接力推理，27B–70B 模型可跨机运行
- OpenAI 与 Anthropic 兼容 API
- 无账户、无订阅、无加密货币激励，应用自动更新
- 支持 21 种语言界面与 Private Mode 本地隔离

## 适用场景

- 离线/本地跑私有聊天助手，对话不出本机
- 给 Claude Code、Continue 等编码工具配本地模型免按 token 计费
- 家庭/办公室多台设备组网共享大模型
- 让闲置旧电脑加入 swarm 提供算力

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L114:  or Anthropic's API — chat apps, agent frameworks, Home Assistant, OpenClaw —
> L128: An AI model is built from a stack of layers. SwarmLLM cuts a model into parts,
> L139: - **No central server.** Computers find each other on their own, even behind

## 星数曲线

```mermaid
xychart-beta
    title "enapt/SwarmLLM 星数(近 17 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-28"]
    y-axis "stars" 59 --> 96
    line [63, 65, 66, 67, 68, 70, 62, 82, 84, 85, 86, 87, 88, 90, 91, 93, 93]
```

2026-10-26 63 → 2026-11-28 93（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `713da18a53ce` · [字段定义](../../DATASET.md)*
