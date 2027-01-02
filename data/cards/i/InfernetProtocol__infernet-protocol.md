# InfernetProtocol/infernet-protocol

⭐ 32 · JavaScript · ISC · 推送 2026-12-30 · [GitHub](https://github.com/InfernetProtocol/infernet-protocol) · [官网](https://infernetprotocol.com) · 组织维护

**去中心化 GPU 推理市场协议：出租 GPU 获取加密货币报酬**

运行在 c0mpute p2p 基座之上的工作负载插件，提供单 GPU 推理（7B–70B）、可并行批处理（嵌入、图像网格）、LoRA 微调与异步分布式训练（DiLoCo 风格）的交易市场。GPU 节点以 Nostr 签名请求认证，不持有数据库凭证、可以仅出站方式运行；控制平面为 Next.js 仪表盘，支持 Supabase 自托管或官方云。多引擎适配 Ollama/vLLM 等，多币种支付，CLI 一条命令完成安装注册。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 c0mpute 插件一条命令安装并注册为 AI 推理工作负载类型
- 多引擎推理适配：Ollama（GPU/Apple Silicon/CPU）、vLLM、Mojo+MAX（实验性）
- Nostr 签名认证模型：节点无数据库凭证，可运行在无特权用户、仅出站模式
- 工作负载分级（IPIP-0010）覆盖单卡实时、跨提供商流水线并行与异步分布式训练

## 适用场景

- 把自己闲置的 GPU 机器接入网络承接推理任务赚取加密货币
- 通过 OpenAI 兼容 API 调用网络上的分布式推理服务
- 在 RunPod/Vast.ai 等平台用 user-data 一行命令零接触部署 GPU 节点

## 场景标签

`推理引擎` `微调` · 领域:训练与推理

## 证据(README 行号)

> L5: A decentralized GPU compute marketplace for **inference and distributed training**, running as a workload plugin on 
> L7: **Infernet runs on c0mpute.** The peer discovery + auction substrate (libp2p Kad-DHT + gossipsub) lives in c0mpute, 
> L116: - **Multi-engine inference** — pluggable adapter (IPIP-0009) over Ollama (any GPU + Apple Silicon + CPU), vLLM (NV

## 星数曲线

```mermaid
xychart-beta
    title "InfernetProtocol/infernet-protocol 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-04 31 → 2027-01-02 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `40ed52ea4bcd` · [字段定义](../../DATASET.md)*
