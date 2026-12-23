# Mesh-LLM/mesh-llm

⭐ 4,409 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Mesh-LLM/mesh-llm) · [官网](http://meshllm.cloud/) · 组织维护

**跨机器汇聚 GPU 的分布式 LLM 服务网格，暴露 OpenAI 兼容 API**

Mesh LLM 将多台机器的 GPU 与内存汇聚为一个网格，对外暴露统一的 OpenAI 兼容 API（端口 9337）。单机可跑的模型本地服务，否则按 model 字段路由到能服务的对等节点，超大模型用 Skippy 阶段切分跨节点执行。节点间用 QUIC 加密传输，通过 Nostr 公开发现或邀请令牌加入网格。推理内核由独立仓库 Skippy 提供，运行时在启动时加载；本仓库只含 host、控制台、网站与 SDK。支持插件体系（支付、MoA、Flash-MoE 等）。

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

- 多机汇聚 GPU/内存，提供统一 OpenAI 兼容 /v1 API
- mesh/auto 虚拟模型字段自动路由到可用对等节点
- Skippy 阶段切分支持单机装不下的大模型
- 同一监听器可服务 GGUF LLM、whisper.cpp 音频转录与 ONNX 任务模型

## 适用场景

- 把闲置的多台机器 GPU 组成私有推理网格供 agent 调用
- 单卡装不下的大模型用切分方式跨节点运行
- 以付费推理服务换取收益
- 本地提供聊天、转录、OCR、图像分类等统一 API

## 场景标签

 · 领域:LLM 基础设施/分布式推理

## 证据(README 行号)

> L5: Mesh LLM pools GPUs and memory across machines and exposes the result as one
> L6: OpenAI-compatible API at `http://localhost:9337/v1`. Start one node, add more
> L15: adds peer discovery, transport, routing, plugins and the console around the

## 星数曲线

```mermaid
xychart-beta
    title "Mesh-LLM/mesh-llm 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4177 --> 4430
    line [4198, 4212, 4225, 4231, 4235, 4243, 4251, 4264, 4274, 4288, 4294, 4302, 4305, 4333, 4344, 4351, 4354, 4358, 4362, 4367, 4375, 4379, 4381, 4392, 4401, 4409]
```

2026-11-24 4,198 → 2026-12-23 4,409（+211）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `37fff2e817ea` · [字段定义](../../DATASET.md)*
