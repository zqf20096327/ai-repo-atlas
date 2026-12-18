# Manthan-Labs-AI/manthan-run

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Manthan-Labs-AI/manthan-run) · [官网](https://manthanlabs.io) · 组织维护

**面向 Apple Silicon Mac 的本地 LLM 推理服务器，提供 OpenAI/Anthropic 兼容 API**

在 macOS 14+ 的 Apple Silicon Mac 上运行开源权重模型的本地推理服务器，内置固定版本的 llama.cpp（Metal）引擎并提供实验性 MLX 后端。暴露 OpenAI Chat Completions 与 Anthropic Messages 两种 API（含流式与工具调用），监听 127.0.0.1:11500。提供内存感知的模型推荐、固定版本下载与 SHA-256 校验，模型下载自 Hugging Face。无账号、无遥测，下载后可离线运行；另有可选的 Manthan Cloud 连接模式（按用量计费）。通过安装脚本安装，发布经 minisign 签名验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI Chat Completions 与 Anthropic Messages 双 API，支持流式与工具调用
- 内置固定版本 llama.cpp 引擎（Metal），另有实验性 MLX 后端
- 内存感知模型推荐、固定版本下载与 SHA-256 校验，下载后可完全离线服务
- minisign 签名发布，manthan update 仅安装验证通过的版本并支持回滚

## 适用场景

- 在 Mac 本地运行开源模型，为 Claude Code/OpenCode 提供本地推理后端
- 给自己应用接入 OpenAI 兼容的本地 API 而不使用云端
- 无网络环境下运行已下载的模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Run open-weight models on Apple Silicon. Power Claude Code, OpenCode and your own applications with
> L77: - **Familiar APIs.** OpenAI Chat Completions and Anthropic Messages, with streaming and tool calls.
> L78: - **A real runtime.** A pinned llama.cpp engine with Metal is built into the binary and keeps the

## 星数曲线

```mermaid
xychart-beta
    title "Manthan-Labs-AI/manthan-run 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d6d9a1938791` · [字段定义](../../DATASET.md)*
