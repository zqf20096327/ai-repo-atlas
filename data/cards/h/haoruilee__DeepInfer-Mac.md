# haoruilee/DeepInfer-Mac

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/haoruilee/DeepInfer-Mac) · 个人维护 · 中文 README

**在 Apple Silicon Mac 上用 SSD 专家流式运行 DeepSeek 大模型推理**

基于 MLX 的推理引擎，在 Apple Silicon 上运行 DeepSeek-V4.1-Flash（748.5B 权重，338 GiB 转换检查点）与 Qwen3 系列 4-bit 检查点。以 SSD expert streaming 替代多 GPU 专家并行：常驻稠密权重约 7.6 GiB，按 token 路由的专家从 SSD 按需读取。提供 chat、OpenAI 兼容 HTTP 服务、离线批量生成 CLI、结构化输出、图像输入，以及经 Thunderbolt 互联的多 Mac 解码流水线。为独立社区项目，灵感来自 DeepSeek 的 DeepInfer。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SSD expert streaming：专家权重按需从 SSD 读取，常驻权重 7.6 GiB 运行 338 GiB 检查点
- 多 Mac Thunderbolt 流水线批量解码（64 prompts × 160 samples，103.6 tok/s）
- OpenAI / Anthropic / Responses 兼容服务与离线 batch CLI，支持断点续跑
- 结构化输出、图像输入、长上下文 prefill 索引器（DoSA-Metal 加速）

## 适用场景

- 在 24 GB MacBook Air 上运行超大规模 MoE 模型推理
- 离线批量生成大批量样本并断点续跑
- 用多台 Mac 通过 Thunderbolt 组建推理流水线
- 本地部署 OpenAI 兼容的文本服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: of DeepSeek's DeepInfer on MLX,
> L121: - OpenAI / Anthropic / Responses-compatible server on deepseek-recipe

## 星数曲线

```mermaid
xychart-beta
    title "haoruilee/DeepInfer-Mac 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-09", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-29"]
    y-axis "stars" 9 --> 18
    line [10, 11, 12, 13, 15, 16, 17, 17]
```

2026-11-30 10 → 2026-12-29 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `d6188d82d3ba` · [字段定义](../../DATASET.md)*
