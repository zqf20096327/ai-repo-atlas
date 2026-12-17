# yunwei37/modelos

⭐ 111 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/yunwei37/modelos) · 个人维护

**直接启动并经 HTTP 提供 LLM 推理的裸金属操作系统**

用 Rust 编写的面向模型的操作系统：无进程、无用户空间、无文件系统，内核以 ring 0 直接驱动 GPU，管理权重、KV 缓存、专家与 GPU 程序等对象，替代通用 OS 的分页/进程/调度器/套接字/文件等抽象。机器启动后即以 HTTP/SSE 提供推理服务，支持单卡多模型与显存共享预算；训练部分对象已就位但前反向 Step 仍在开发。需 Python 3.11+、预置权重与 KVM/VFIO 环境，支持 RTX 5090 等 NVIDIA GPU。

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

- 内核 ring 0 直接驱动 GPU，复用 cuBLAS/SGLang 等生产二进制的 GPU kernel
- 以对象组/镜像/实例/Step 替代分页、进程、调度器、文件等 OS 抽象
- HTTP/SSE 服务，支持 JSON 与 SSE 流式补全及就绪探针
- OS 级显存预算：模型按需求借用显存，空闲模型驻留 RAM 可 1.19 秒恢复

## 适用场景

- 在 GPU 裸金属或 GPU 直通的 KVM 虚拟机上直接提供模型推理服务
- 在单张 32GB 卡上同时服务多个模型并共享显存
- 对冷启动时间敏感的模型服务场景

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
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 56 --> 112
    line [60, 75, 92, 95, 98, 100, 104, 107, 108, 108]
```

2026-11-30 60 → 2026-12-17 108（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `911ff1f79a1e` · [字段定义](../../DATASET.md)*
