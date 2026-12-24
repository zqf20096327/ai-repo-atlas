# yunwei37/modelos

⭐ 115 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yunwei37/modelos) · 个人维护

**直接启动进模型服务的 LLM 推理/训练裸金属操作系统**

用 Rust 编写的面向模型的操作系统，无进程、用户态与文件系统，内核直接管理模型权重、KV 缓存、专家与 GPU 程序，并从 ring 0 驱动 GPU，通过 HTTP/SSE 提供推理服务。启动后即进入模型服务状态，支持单卡多模型共存、模型停靠与唤醒，按 Step 组织 GPU 工作轮次。面向拥有 GPU 裸机或 GPU 直通虚拟机的部署者，快速启动路径依赖 Python 3.11+ 与预置权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内核直接从 ring 0 驱动 GPU，启动即提供 HTTP/SSE 模型服务
- 权重、KV、专家与 GPU 程序作为 Objects 在 VRAM/RAM/磁盘间放置
- 机内全局 VRAM/RAM 预算，空闲模型停靠到 RAM、按请求截止时间唤醒
- 训练侧对象（适配器、Adam 矩、Step 梯度）已就位

## 适用场景

- 在 GPU 裸机或 GPU 直通虚拟机上直接启动推理服务
- 在单张 32 GB 显卡上同时服务多个模型
- 面向 OS 级 RSI 研究提供实验环境

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3:  A bare-metal operating system for LLM inference and training.
> L10: unchanged from production binaries (cuBLAS, Strata, SGLang), and answers
> L11: HTTP/SSE requests with tokenization, batching and GPU launch all on one core.

## 星数曲线

```mermaid
xychart-beta
    title "yunwei37/modelos 星数(近 12 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 55 --> 119
    line [60, 75, 92, 95, 98, 100, 104, 107, 108, 111, 112, 114]
```

2026-11-30 60 → 2026-12-24 114（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c57b0384498c` · [字段定义](../../DATASET.md)*
