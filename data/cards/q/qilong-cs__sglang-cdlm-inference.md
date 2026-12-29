# qilong-cs/sglang-cdlm-inference

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/qilong-cs/sglang-cdlm-inference) · [官网](https://qilong-cs.github.io/sglang-cdlm-inference-blog/) · 组织维护

**在 SGLang 中服务连续扩散语言模型的推理扩展**

该仓库为 SGLang 增加两条针对连续扩散语言模型 SIGMA 的原生解码路径：Diffusion-Only Decoding（DDIM/DDPM、diffusion-aware KV cache 管理、请求内与请求间优化、连续 batching、CUDA Graphs）与 Self-Speculative Decoding（扩散起草加自回归验证、保留已验证前缀 KV、批式起草与验证 CUDA Graphs）。提供预编译 wheel 安装、模型指南、基准复现协议与独立评测流程，附三个已验证 checkpoint 及性能测量方法说明。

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

- 两条 SIGMA 解码路径：Diffusion-Only 与 Self-Speculative Decoding
- diffusion-aware KV cache 管理与连续 batching
- 起草与验证阶段均支持批式 CUDA Graphs
- 提供基准复现协议（每工作负载 64 次计时请求、seed 17）

## 适用场景

- 用 SGLang 服务 Nemotron-Labs-Sigma 系列扩散语言模型
- 复现论文中的延迟与吞吐基准结果
- 对蒸馏 checkpoint 运行自推测解码服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Continuous Diffusion Language Models generate text by denoising continuous
> L9: paths to SGLang.
> L82: This project builds on SGLang and

## 星数曲线

```mermaid
xychart-beta
    title "qilong-cs/sglang-cdlm-inference 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `abb16f4db111` · [字段定义](../../DATASET.md)*
