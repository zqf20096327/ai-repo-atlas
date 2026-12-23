# enapt/SwarmLLM

⭐ 109 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 组织维护

**本地运行开源大模型的桌面应用，支持多机协同跑超大模型**

基于 Rust 与 Candle 推理引擎的本地 LLM 应用：单机提供 ChatGPT 式聊天界面，并暴露 OpenAI/Anthropic 兼容 API（chat completions、Responses、Messages、embeddings、tool calls、MCP server），可接入 OpenAI SDK、Claude Code、Continue、Cline、Open WebUI 等工具。特色机制是通过 libp2p 点对点网络将模型按层切分到多台计算机 pipeline 并行运行（最高 70B），模型部件从 Hugging Face 分块下载并做哈希校验。面向想在自己电脑上免费使用开源模型的个人与开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Anthropic 兼容 API（含 MCP server），单二进制、无 Python 运行时
- libp2p 点对点多机 pipeline 并行，可运行单机装不下的 27B–70B 模型
- GGUF 模型分块下载与哈希校验，各节点只保留持有的部分
- 提供 Windows/Mac/Linux 安装包、Docker 与 .deb/.rpm

## 适用场景

- 在自己电脑上私密使用开源大模型，对话不离开本机
- 把 Claude Code、Continue 等编码工具指向本地开源模型，不按 token 付费
- 和朋友组网协同运行超出单机显存的大模型
- 让家中闲置电脑加入网络贡献算力

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: A ChatGPT-style app for everyone, and an OpenAI- and Anthropic-compatible
> L177: An AI model is built from a stack of layers. SwarmLLM cuts a model into parts,
> L214: - **Its own inference engine.** Built on Candle with CUDA kernels of our own

## 星数曲线

```mermaid
xychart-beta
    title "enapt/SwarmLLM 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 90 --> 110
    line [91, 93, 94, 95, 96, 98, 97, 98, 99, 100, 101, 102, 103, 106, 109, 109]
```

2026-11-24 91 → 2026-12-23 109（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e9c4a874b815` · [字段定义](../../DATASET.md)*
