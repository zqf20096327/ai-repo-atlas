# ApatheticMioz/glimmer-forge

⭐ 44 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ApatheticMioz/glimmer-forge) · 个人维护

**面向单卡 RTX 3090 的 Muse Glimmer 1.5 30B 推理引擎**

以 Rust + CUDA 实现的本地推理引擎，运行 Meta Muse Glimmer 1.5 30B，加载标准 GGUF 权重，提供三档运行档位（1M Q4_K、2M IQ3_XXS、Abliterated+LoRA），支持 1M/2M 统一 KV 池、DFlash-2 投机解码、融合 LoRA 多适配器、ViT-G/14 视觉与 RAM/磁盘 KV 分层；以单二进制分发，对外提供 OpenAI 与 Anthropic 兼容的 HTTP/SSE 接口、Prometheus /metrics 与 JSONL 诊断。面向在 24 GB 级单卡上运行该模型的本地部署用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制加载标准 GGUF 权重，三档运行档位
- 1M/2M 统一 KV 池、DFlash-2 投机解码、运行时多适配器融合 LoRA
- 提供 OpenAI 与 Anthropic 兼容 HTTP/SSE API 及 Prometheus /metrics
- 支持 RAM/磁盘 KV 分层与可配置快照缓存

## 适用场景

- 在单张 RTX 3090 上本地部署 30B 长上下文模型
- 为并发编码 agent 提供本地长上下文推理服务
- 需要运行时加载 LoRA 适配器的推理场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: Glimmer Forge is a native Rust + CUDA (`sm_86` / `sm_89` / `sm_120`) inference engine for Meta Muse Glimmer 1.5 30B
> L19: Glimmer Forge is a native Rust + CUDA (`sm_86` / `sm_89` / `sm_120`) inference engine for Meta Muse Glimmer 1.5 30B

## 星数曲线

```mermaid
xychart-beta
    title "ApatheticMioz/glimmer-forge 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 47
    line [11, 17, 21, 29, 38, 44, 44]
```

2026-12-26 11 → 2027-01-02 44（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b6cb9ec3afff` · [字段定义](../../DATASET.md)*
