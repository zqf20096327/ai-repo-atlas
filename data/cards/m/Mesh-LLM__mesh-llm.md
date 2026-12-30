# Mesh-LLM/mesh-llm

⭐ 4,437 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Mesh-LLM/mesh-llm) · [官网](http://meshllm.cloud/) · 组织维护

**把多台机器的 GPU/内存聚合成一个 OpenAI 兼容 API 的分布式 LLM 运行时**

Mesh 是跨机器池化 GPU 与内存的分布式推理层：多节点组成 mesh，将请求按 model 字段路由到能承载该模型的节点，聚合暴露一个 OpenAI 兼容 API（端口 9337）与 Web 控制台（3131）。推理由其姊妹仓库 Skippy 提供，包括本地推理、对超单机容量的模型做阶段拆分执行。节点间用 QUIC/Iroh 加密传输，支持 Nostr 公开发现与邀请 token 加入。面向想私有或公开共享算力、运行 agent 与聊天的开发者和自托管者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多节点池化算力，暴露单个 OpenAI 兼容 API（localhost:9337/v1）
- Skippy 阶段拆分让单机放不下的大模型跨节点运行
- QUIC+Iroh 加密点对点传输，支持 Nostr 公开发现与邀请 token 私有加入
- 支持 GGUF、whisper.cpp、ONNX 模型及 OCR/图像等任务路由

## 适用场景

- 把家里多台机器的 GPU 拼起来跑一个大模型
- 加入公共 mesh 出借算力或按推理量收费
- 给 Claude Code/Goose 等 agent 工具提供本地 OpenAI 接口
- 局域网多机集群部署自托管 LLM 服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Mesh LLM pools GPUs and memory across machines and exposes the result as one
> L6: OpenAI-compatible API at `http://localhost:9337/v1`. Start one node, add more
> L15: adds peer discovery, transport, routing, plugins and the console around the
> L123: - **Mesh routing.** Every node exposes the same `/v1` API. Requests are routed

## 星数曲线

```mermaid
xychart-beta
    title "Mesh-LLM/mesh-llm 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 4233 --> 4455
    line [4251, 4264, 4274, 4288, 4294, 4302, 4305, 4333, 4344, 4351, 4354, 4358, 4362, 4367, 4375, 4379, 4381, 4392, 4401, 4409, 4416, 4421, 4420, 4425, 4431, 4437]
```

2026-12-01 4,251 → 2026-12-30 4,437（+186）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8484ab8d769f` · [字段定义](../../DATASET.md)*
