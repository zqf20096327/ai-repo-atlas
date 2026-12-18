# yunwei37/modelos

⭐ 111 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/yunwei37/modelos) · 个人维护

**面向 LLM 推理与训练的裸机操作系统，启动即提供 HTTP 模型服务**

用 Rust 编写的专用操作系统，无进程、用户空间与文件系统，内核直接管理模型权重、KV 缓存、专家与 GPU 程序，并从 ring 0 驱动 GPU。HTTP/SSE 服务的分词、批处理与 GPU 启动在单核上完成；GPU 内核直接取自生产二进制（cuBLAS、SGLang 等）。通过 VFIO 将整卡 GPU 交给 KVM 虚拟机中的内核，支持多模型共享一张卡、模型停放与唤醒。训练路径已有对象与接口，前向/反向 Step 仍在开发。当前仅支持 README 列出的 Qwen 系列模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 无进程/无文件系统的模型专用内核，从 ring 0 驱动 GPU
- HTTP/SSE 推理服务，支持 OpenAI JSON 与 SSE chat completions
- 多模型共享单卡，含 VRAM/RAM 全机预算与模型停放机制
- 附带 smoke 测试与 watchdog 监督工具

## 适用场景

- 在单张 GPU 机器上以裸机/KVM 直通方式启动模型服务
- 在同一 GPU 上并行服务多个模型
- 需要低冷启动延迟的模型服务场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  A bare-metal operating system for LLM inference and training.
> L10: unchanged from production binaries (cuBLAS, Strata, SGLang), and answers
> L11: HTTP/SSE requests with tokenization, batching and GPU launch all on one core.

## 星数曲线

```mermaid
xychart-beta
    title "yunwei37/modelos 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18"]
    y-axis "stars" 55 --> 116
    line [60, 75, 92, 95, 98, 100, 104, 107, 108, 111]
```

2026-11-30 60 → 2026-12-18 111（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `adc2fd01c5d3` · [字段定义](../../DATASET.md)*
