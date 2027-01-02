# KyaniteLabs/SandRunes

⭐ 13 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/KyaniteLabs/SandRunes) · [官网](https://sandrunes.dev) · 组织维护

**跨厂商 Vulkan/裸机加速的本地 GGUF 模型推理引擎**

llama.cpp 的分支，保留上游工具（llama-cli、llama-bench、llama-server）并替换权重读取与 token 计算的 kernel，按 GPU 厂商做调优：Apple Silicon（Honeykrisp/Metal）、NVIDIA Turing+、AMD RDNA2、Intel Gen9。支持 185 种架构与 29 种 GGUF 数据类型，现有 GGUF 文件可直接使用。提供 CLI（doctor/advise/quantize/serve）、OpenAI 兼容 API、本地 Web GUI、投机解码与 Fleet Mesh 多设备路由。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 保留上游 llama.cpp 工具链，现有 GGUF 文件跨 185 种架构不变可用
- 按厂商调优的 matmul/decode kernel、SoA 权重重排与图融合（FlashAttention、MoE、GQA）
- sandrunes CLI 提供 doctor 诊断、量化质量门、投机解码与 roofline 估算
- Fleet Mesh：LAN/Tailnet 节点发现、KV 前缀亲和路由、OpenAI/Anthropic 兼容端点

## 适用场景

- 在 Apple Silicon（含 Asahi Linux）或 Steam Deck 等设备上本地运行 GGUF 模型
- 把手持设备/迷你 PC 组成推理网格并按负载路由请求
- 对现有 GGUF 权重做带 KLD 质量门的量化与 KV 缓存策略规划

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L12: **SandRunes is a llama.cpp fork that runs local GGUF language, vision and audio models faster on the silicon you al
> L51: Type `sandrunes` with no arguments for this starter card, or `sandrunes serve model.gguf --foreground` for an OpenA

## 星数曲线

```mermaid
xychart-beta
    title "KyaniteLabs/SandRunes 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 7 --> 14
    line [8, 12, 13, 13]
```

2026-12-28 8 → 2027-01-02 13（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `408ca74a58be` · [字段定义](../../DATASET.md)*
