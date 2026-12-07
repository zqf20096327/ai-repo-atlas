# enapt/SwarmLLM

⭐ 98 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 组织维护

**在本地电脑运行 AI 聊天模型，并可多机联网协同运行大模型**

免费开源应用，在本机运行开放模型提供 ChatGPT 风格聊天界面；当模型超出单机容量时，多台安装该应用的电脑通过互联网各持有模型一部分（按层切分），接力完成推理。无需账号、无订阅、无加密货币，支持自动更新，提供 OpenAI 与 Anthropic 兼容 API 供外部工具接入。分发形式包括 Windows/macOS/Linux 预编译包、.deb/.rpm 包、Docker 镜像；模型分片在传输与启动时做校验。限制：Intel 芯片 Mac 不支持，.deb/.rpm 与 Docker 镜像不能自动更新。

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

- 模型按层切分多机分布式推理，无中心服务器，节点自动发现
- 提供 OpenAI 与 Anthropic 兼容 API，可接 Claude Code、Continue、Cline、Home Assistant 等
- 应用自带 21 种语言界面，显示每个回答所用的模型与耗时
- GPU/CPU 多版本安装包，并提供 .deb/.rpm 与 Docker 镜像

## 适用场景

- 在本地运行模型作为不外传对话的私人助手
- 把本地模型接到编码工具替代按 token 计费
- 家中或办公室多台电脑组队运行单机放不下的大模型
- 利用无独显的旧电脑参与共享算力

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L12: SwarmLLM is a free app that gives you a ChatGPT-style assistant running on
> L113: - **Your own apps, agents and smart home.** Anything that works with OpenAI's
> L128: An AI model is built from a stack of layers. SwarmLLM cuts a model into parts,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `3ee9bb37f3c1` · [字段定义](../../DATASET.md)*
