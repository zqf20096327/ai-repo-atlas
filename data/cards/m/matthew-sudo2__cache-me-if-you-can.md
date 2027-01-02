# matthew-sudo2/cache-me-if-you-can

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/matthew-sudo2/cache-me-if-you-can) · 个人维护

**从零实现的迷你 LLM 推理服务实验项目**

围绕 Qwen2.5-0.5B 在 6 GB RTX 4050 上构建的实验性推理服务项目：从朴素的 model.generate() 实现出发，按 8 个 act（OOM、continuous batching、chunked prefill、paged KV cache、抢占换出、前缀缓存、准入控制）逐步复现瓶颈并实现对应机制。每次运行生成事件与遥测 trace，可在 Serving Inspector 仪表盘实时查看、回放或导出离线 HTML。全部测试可在 CPU 上运行；项目自述为教育性质，非生产推理框架，不支持多 GPU、多模型架构与训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 8 个 act 覆盖 continuous batching、chunked prefill、Paged KV Cache、前缀缓存与准入控制
- 每次实验输出事件/遥测 trace，仪表盘支持实时查看与离线 HTML 回放
- TTFT、TPOT、吞吐、峰值 VRAM、KV 利用率等指标的前后对比
- 全部 56 项测试可在 CPU 运行，无需 NVIDIA GPU

## 适用场景

- 动手复现 LLM 服务中的显存、调度与缓存瓶颈
- 为推理引擎的 KV cache 与 batching 机制补系统课
- 用仪表盘逐步回放并分析一次 OOM 或排队延迟

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L30: Cache Me If You Can is an experimental LLM inference server built around Qwen2.5-0.5B and a 6 GB RTX 4050 Laptop GP
> L44: Modern LLM serving engines like vLLM, SGLang, and TensorRT-LLM solve problems that aren't immediately visible when 
> L211: This is an educational systems engineering project, not a production inference framework.

## 星数曲线

```mermaid
xychart-beta
    title "matthew-sudo2/cache-me-if-you-can 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-30 13 → 2027-01-02 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9b004ec2496b` · [字段定义](../../DATASET.md)*
