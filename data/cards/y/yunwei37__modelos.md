# yunwei37/modelos

⭐ 111 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/yunwei37/modelos) · 个人维护

**直接在裸机上运行大模型推理/训练的操作系统**

用 Rust 编写的面向模型管理的操作系统：无进程、无用户空间、无文件系统，内核直接从 ring 0 驱动 GPU，通过 HTTP/SSE 提供模型服务。将权重、KV 缓存、专家等作为对象统一管理，单机可承载多个模型共享显存。需 GPU 裸机或 VFIO 直通的 KVM 虚拟机，当前训练的前向/反向 Step 仍在开发中，仅支持 greedy 解码。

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

- 内核从 ring 0 直接驱动 GPU，启动后即提供 HTTP/SSE 模型服务
- 对象组管理权重/KV/专家，多模型共享一张 GPU 并支持驻留（park）与唤醒
- README 列出与 llama.cpp/vLLM/SGLang 的对比基准数据及可复现的 job ID
- 训练部分已有对象接口（适配器/Adam 矩/梯度），前向反向仍在开发

## 适用场景

- 在 GPU 裸机上以操作系统方式部署模型推理服务
- 单卡跑多个 Qwen 模型并按需分配显存
- 对冷启动延迟敏感的模型服务场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  A bare-metal operating system for LLM inference and training.
> L6: ModelOS is an operating system built for models, written in Rust. It has no
> L10: unchanged from production binaries (cuBLAS, Strata, SGLang), and answers

## 星数曲线

```mermaid
xychart-beta
    title "yunwei37/modelos 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 55 --> 116
    line [60, 75, 92, 95, 98, 100, 104, 107, 108, 111, 111]
```

2026-11-30 60 → 2026-12-20 111（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ff8722fd1210` · [字段定义](../../DATASET.md)*
