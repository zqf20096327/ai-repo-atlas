# yunwei37/modelos

⭐ 108 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/yunwei37/modelos) · 个人维护

**面向 GPU 机器的 LLM 推理裸金属操作系统**

用 Rust 编写的以模型为管理对象的操作系统：无进程、无用户态、无文件系统，内核直接从 ring 0 驱动 GPU，通过 HTTP/SSE 提供模型服务。以对象组统一管理权重、KV 缓存、专家与 GPU 程序，用 Images/Instances 与 Steps 替代进程与调度器抽象，全机共享 VRAM/RAM 预算，空闲模型可停驻并在请求到达时唤醒。GPU 需通过裸金属或 KVM/VFIO 直通提供；训练模块处于开发中。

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

- 内核直接在 ring 0 驱动 GPU，沿 NIC→TCP→HTTP→tokenizer→GPU launch 单核流水线处理请求
- 以 Images/Instances/Steps 替代进程与调度器，权重经 DMA 在磁盘/RAM/VRAM 间放置
- 全机统一 VRAM/RAM 预算，支持多模型共享一张 GPU 与空闲模型停驻/唤醒
- README 给出与 llama.cpp、SGLang、vLLM 的基准数据及 job ID 收据

## 适用场景

- 在单卡 GPU 机器上以裸金属或 KVM 直通方式直接启动模型服务
- 在一块 GPU 上同时服务多个模型并按需分配显存
- 需要低冷启动延迟、模型可停驻唤醒的服务场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  A bare-metal operating system for LLM inference and training.
> L10: unchanged from production binaries (cuBLAS, Strata, SGLang), and answers
> L11: HTTP/SSE requests with tokenization, batching and GPU launch all on one core.
> L135: - **Inference** serves complete HTTP/SSE requests for every model above, one

## 星数曲线

```mermaid
xychart-beta
    title "yunwei37/modelos 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 56 --> 112
    line [60, 75, 92, 95, 98, 100, 104, 107, 108, 108]
```

2026-11-30 60 → 2026-12-17 108（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f9e75dcc77ed` · [字段定义](../../DATASET.md)*
