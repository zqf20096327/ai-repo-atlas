# Mesh-LLM/mesh-llm

⭐ 4,367 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Mesh-LLM/mesh-llm) · [官网](http://meshllm.cloud/) · 组织维护

**跨机器共享 GPU 的分布式 LLM 服务网格，统一 OpenAI 兼容 API**

Mesh 将多台机器的 GPU 与内存池化，通过 QUIC/Iroh 加密点对点传输与 Nostr 公开发现组成推理网格，对外暴露统一的 OpenAI 兼容 API（默认端口 9337）与 Web 控制台。模型管理、原生推理与分层切分执行由独立的 Skippy 仓库承担，本仓库仅包含 host、控制台、网站与 SDK。支持单机本地、网格路由、跨节点 stage split 三种执行方式，可通过插件扩展支付、MoA 等功能。适合需要在多台设备间共享算力运行 LLM 的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多机 GPU/内存池化，暴露 OpenAI 兼容 /v1 API
- QUIC 端到端加密的点对点推理传输与 Nostr 公开发现
- Skippy stage split 支持超出单机容量的模型
- 除 LLM 外支持 Whisper 音频转录与 ONNX 任务模型（OCR/图像）

## 适用场景

- 把家里多台设备的 GPU 拼起来跑一个本地大模型
- 和朋友组建私有网格，共享算力给各自的 agent 使用
- 单机显存放不下的大模型用分层切分方式运行

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Mesh LLM pools GPUs and memory across machines and exposes the result as one
> L15: adds peer discovery, transport, routing, plugins and the console around the
> L123: - **Mesh routing.** Every node exposes the same `/v1` API. Requests are routed

## 星数曲线

```mermaid
xychart-beta
    title "Mesh-LLM/mesh-llm 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 4130 --> 4388
    line [4151, 4163, 4172, 4181, 4189, 4198, 4212, 4225, 4231, 4235, 4243, 4251, 4264, 4274, 4288, 4294, 4302, 4305, 4333, 4344, 4351, 4354, 4358, 4362, 4367, 4367]
```

2026-11-18 4,151 → 2026-12-17 4,367（+216）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `b5b530e1e6f7` · [字段定义](../../DATASET.md)*
