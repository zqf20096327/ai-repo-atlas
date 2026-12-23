# ai-decentralized/BloomBee

⭐ 139 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/ai-decentralized/BloomBee) · 组织维护

**P2P 网络上分片托管大模型，用闲置 GPU 协作推理与微调**

去中心化 LLM 服务系统：把模型的 transformer 层切分到 P2P 网络的多个节点上，各节点用约 4 GB 级 VRAM 的 GPU 托管部分层，客户端通过 DHT 自动发现并路由节点完成推理。通信优化包括张量卸载、互联网上的投机解码（EAGLE-2）、无损激活压缩与微批流水。支持 LoRA/提示微调，兼容任意匹配架构的 HuggingFace 模型，提供 CLI 与 Python API。客户端机器无需 GPU；外部访问需公网 IP 或端口转发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- transformer 层跨 P2P 节点分片托管，单卡 ~4 GB VRAM 即可参与
- 张量卸载、无损激活压缩、微批流水等通信优化
- EAGLE-2 投机解码运行时，支持 33B 级以上目标
- 标准 LoRA 训练与 int8/nf4 量化选项

## 适用场景

- 用分散的低配 GPU 协作服务超大模型推理
- 无需单台高配机器即可运行 405B 级模型的推理
- 在去中心化网络上进行分布式 LoRA 微调

## 场景标签

`推理引擎` `微调` · 领域:训练与推理

## 证据(README 行号)

> L4: The rapid rise of generative AI has boosted demand for large language model (LLM) inference services. While propriet
> L54: A **Distributed Hash Table (DHT)** keeps track of which server hosts which layers. The client automatically discove
> L70: Any HuggingFace model with a matching architecture can be served. Use `AutoDistributedModelForCausalLM` to load a m

## 星数曲线

```mermaid
xychart-beta
    title "ai-decentralized/BloomBee 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-04", "2026-12-23"]
    y-axis "stars" 136 --> 140
    line [137, 139, 139]
```

2026-11-24 137 → 2026-12-23 139（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4a9c92eb2d99` · [字段定义](../../DATASET.md)*
