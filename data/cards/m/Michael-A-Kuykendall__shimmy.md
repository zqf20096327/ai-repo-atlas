# Michael-A-Kuykendall/shimmy

⭐ 6,062 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Michael-A-Kuykendall/shimmy) · 个人维护 · 中文 README

**本地 GGUF 推理服务器，提供 OpenAI 兼容 API**

以 Rust 编写的本地 GGUF 推理服务器与 CLI，单二进制分发，通过 WebGPU/WGSL 在 GPU 上运行，无需 Python。提供 OpenAI 兼容端点（模型列表、JSON chat/text 补全、chat-only SSE），支持模型懒加载与可选预热。支持范围受认证矩阵约束：仅 Qwen3 与 Llama 3.2 3B 的部分量化用例经全 logits 比对验证，Gemma2、MoE、MLA、多模态等执行器未启用，tool calling 未实现。非回环绑定需 SHIMMY_API_KEY。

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

- OpenAI 兼容端点：模型列表、JSON chat/text 补全、chat-only SSE
- 纯 Rust/WGSL 实现，单二进制，cargo 安装
- GGUF 原生，带逐 token 对齐的模板认证测试（15 用例/3 模型）
- 回环免 key，非回环绑定强制 SHIMMY_API_KEY 与来源检查

## 适用场景

- 在本地 GPU 上以 OpenAI 兼容 API 运行 GGUF 模型
- 为需要固定认证模型的推理场景提供确定性覆盖范围
- 无需 Python 环境部署本地 LLM 服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  # Shimmy — Local Inference, OpenAI-Compatible
> L70: Selected OpenAI-compatible endpoints provide model listing, JSON chat/text
> L22: Shimmy is a local GGUF inference server and CLI. This version uses **Airframe 0.4.7** and **shimmyjinja 0.6.0**. It

## 星数曲线

```mermaid
xychart-beta
    title "Michael-A-Kuykendall/shimmy 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6044 --> 6064
    line [6045, 6047, 6046, 6047, 6049, 6051, 6052, 6053, 6055, 6057, 6058, 6059, 6061, 6062, 6063, 6063]
```

2026-12-03 6,045 → 2027-01-02 6,063（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5da12da1470f` · [字段定义](../../DATASET.md)*
