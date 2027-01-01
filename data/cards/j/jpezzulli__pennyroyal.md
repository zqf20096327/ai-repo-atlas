# jpezzulli/pennyroyal

⭐ 241 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/jpezzulli/pennyroyal) · [官网](https://msoexpert.com) · 个人维护

**面向 RTX PRO 6000 GPU 的双模型本地推理引擎**

针对 NVIDIA RTX PRO 6000 Blackwell 单卡或双卡环境，为 Qwen3.8 Flash-Next 与 Mistral 5 NemoChonk Nano 两个模型提供长上下文推理服务。基于 SGLang 与 FlashInfer 构建并含 SM120 自定义内核，通过 Rust HTTP 服务器对外提供 OpenAI 与 Anthropic 兼容接口。关键机制包括 HiCache/NIXL 会话缓存恢复、SM120 投机解码验证内核与专家权重压缩。限定 GPU 型号（96 GB Blackwell），不支持其他硬件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单张 96 GB RTX PRO 6000 上支持最长 524,288（Flash-Next）与 1,048,576（Nano）token 请求
- HiCache 与 NIXL 实现长会话从系统内存或 NVMe 恢复，含循环状态与稀疏注意力索引
- SM120 投机解码内核：草稿提议与目标词表一次性验证
- Flash-Next 专家 scales 无损压缩，缓存 token 容量提升 17.75%

## 适用场景

- 在 RTX PRO 6000 工作站上本地部署 Qwen3.8 Flash-Next 或 Mistral 5 Nano
- 长上下文编码与推理工作负载的高吞吐服务（98K 输入 C16 持续 1,261 tok/s）
- 需要会话编辑、重启后恢复长对话的应用场景
- 通过 OpenAI/Anthropic 兼容接口为本地客户端提供推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **High-performance inference for NVIDIA RTX PRO 6000 Blackwell**
> L16: Penny Royal is a specialized inference engine for **Qwen3.8 Flash-Next** and **Mistral 5 NemoChonk Nano (LeChonk)**
> L18: Penny Royal builds on SGLang and FlashInfer with SM120 kernels for sparse attention, speculative verification and q

## 星数曲线

```mermaid
xychart-beta
    title "jpezzulli/pennyroyal 星数(近 9 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 219 --> 244
    line [221, 226, 230, 231, 230, 236, 241, 242, 241]
```

2026-12-20 221 → 2027-01-01 241（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f7f53792b55e` · [字段定义](../../DATASET.md)*
