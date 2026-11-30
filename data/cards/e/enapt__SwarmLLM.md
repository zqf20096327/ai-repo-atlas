# enapt/SwarmLLM

⭐ 94 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 组织维护

**让普通电脑本地跑开源聊天模型，并可联网组队运行大模型**

Rust 编写的免费开源应用：在本机运行开源模型（Llama、Qwen 等）提供 ChatGPT 式聊天界面，并把模型按层切分、由多台互联网上的计算机接力执行（分布式推理）。提供 OpenAI/Anthropic 兼容 API，可接入 Claude Code、Home Assistant 等现有工具；无账户、无订阅、无加密货币。提供 Windows/macOS/Linux 安装包、deb/rpm 与 Docker 镜像，自动更新，不支持 Intel 芯片 Mac，公共群集下隐私仅有部分保障。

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

- 将模型按层切分，多台机器经互联网接力推理，可运行 27B–70B 级模型
- 提供 OpenAI- 与 Anthropic- 兼容 API
- 模型分片下载与到达时校验，无中心服务器（libp2p）
- 21 种语言界面，提供 Docker/deb/rpm 与自动更新

## 适用场景

- 在本地跑一个对话不留出行的私人助手
- 给 Claude Code/Cline 等编码工具接一个无按 token 计费的本地模型
- 把家里或办公室几台电脑组成一组跑单机装不下的大模型
- 让闲置旧电脑加入群集供他人使用

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L12: SwarmLLM is a free app that gives you a ChatGPT-style assistant running on
> L14: Mistral and others. When a model is too big for one machine, computers running
> L128: An AI model is built from a stack of layers. SwarmLLM cuts a model into parts,

## 星数曲线

```mermaid
xychart-beta
    title "enapt/SwarmLLM 星数(近 16 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-29", "2026-11-30"]
    y-axis "stars" 59 --> 97
    line [66, 67, 68, 70, 62, 82, 84, 85, 86, 87, 88, 90, 91, 93, 94, 94]
```

2026-10-28 66 → 2026-11-30 94（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `fcd075f082ff` · [字段定义](../../DATASET.md)*
