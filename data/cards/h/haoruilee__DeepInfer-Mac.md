# haoruilee/DeepInfer-Mac

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/haoruilee/DeepInfer-Mac) · 个人维护 · 中文 README

**在 Apple Silicon Mac 上以 SSD 专家流式读取运行超大 MoE 模型**

基于 MLX 的推理引擎，面向 Apple Silicon（单台到四台 Mac 经 Thunderbolt 组成的流水线）。核心机制为 SSD expert streaming：常驻稠密权重仅 7.6 GiB，每 token 路由到的专家按需从 SSD 读取，从而在 24 GB MacBook Air 上运行 338 GiB 的 DeepSeek-V4.1-Flash 检查点。另支持 Qwen3-30B-A3B/Qwen3-14B 4-bit 检查点、OpenAI/Anthropic 兼容服务、离线批量生成、结构化输出、图像输入与跨机批量解码。测量数据与 arXiv 技术报告随附。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SSD expert streaming：专家按需读取，338 GiB 权重仅常驻 7.6 GiB
- 多 Mac Thunderbolt 流水线批量解码（四台 24 GB Air 实测 103.6 tok/s 运行）
- OpenAI / Anthropic / Responses 兼容服务与离线批量生成 CLI
- DSpark 推测验证、SWA bounded replay、结构化输出与图像输入

## 适用场景

- 在单台 24 GB MacBook Air 上离线批量采样超大 MoE 模型
- 用多台 Mac 经 Thunderbolt 组成推理流水线提升吞吐
- 对长上下文（16K–128K）做 prefill 与检索测试
- 本地提供 OpenAI 兼容的聊天/文本服务接口

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: DeepInfer-Mac runs large-model inference on Apple Silicon, from a single laptop to a physical four-Mac pipeline. It
> L115: - SSD expert streaming (zero-copy reads into MLX slabs, `gather_qmm` over slots)
> L121: - OpenAI / Anthropic / Responses-compatible server on deepseek-recipe

## 星数曲线

```mermaid
xychart-beta
    title "haoruilee/DeepInfer-Mac 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-27"]
    y-axis "stars" 9 --> 18
    line [10, 11, 12, 13, 15, 16, 17, 17]
```

2026-11-28 10 → 2026-12-27 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `901cff41a70e` · [字段定义](../../DATASET.md)*
