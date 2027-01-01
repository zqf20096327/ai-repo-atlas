# enapt/SwarmLLM

⭐ 114 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 组织维护

**本地与互联网协作运行大模型的开源应用，提供 OpenAI/Anthropic 兼容 API**

用 Rust 编写的单文件应用：在个人电脑上运行 GGUF 开源模型（Llama、Qwen、Gemma、Mistral 等），内置浏览器聊天界面；同时提供 OpenAI 与 Anthropic 兼容的本地 API（chat completions、Responses、Messages、embeddings、tool calls、MCP server）。核心机制是基于 libp2p 的流水线并行：模型切分成分片分布到互联网上的多台计算机协同推理，支持推测解码与分片哈希校验。无账号、自动更新，支持 Windows/Mac/Linux 安装包、Docker 与 .deb/.rpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 libp2p 的流水线并行分布式推理，多台计算机各持模型分片协作运行至 70B
- OpenAI/Anthropic 兼容本地 API（localhost:8800），支持流式、tool calls、embeddings、MCP server
- 自带基于 Candle 的推理引擎，含 CUDA 内核与 x86/Apple 处理器调优
- 流行模型自动获取小型 helper 做推测解码加速

## 适用场景

- 在本地电脑私密运行聊天助手，对话不出本机
- 把 Claude Code、Continue、Cline 等编码工具指向本地开源模型
- 多台家用/办公电脑组网协同运行单机装不下的大模型
- 接入 Home Assistant 等支持 OpenAI/Anthropic API 的应用

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: A ChatGPT-style app for everyone, and an OpenAI- and Anthropic-compatible
> L42: **Building something?** The same install is a drop-in API on `localhost:8800`:
> L180: An AI model is built from a stack of layers. SwarmLLM cuts a model into parts,

## 星数曲线

```mermaid
xychart-beta
    title "enapt/SwarmLLM 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-26", "2026-12-28", "2027-01-01"]
    y-axis "stars" 92 --> 116
    line [94, 95, 96, 98, 97, 98, 99, 100, 101, 102, 103, 106, 109, 112, 114, 114]
```

2026-12-03 94 → 2027-01-01 114（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `fdc04034fa91` · [字段定义](../../DATASET.md)*
