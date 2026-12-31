# yunwei37/modelos

⭐ 117 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/yunwei37/modelos) · 个人维护 · 中文 README

**直接启动进入模型服务的裸金属 LLM 推理操作系统**

以 Rust 编写的面向 LLM 推理与训练的操作系统：无进程、无用户空间、无文件系统，内核直接管理模型权重、KV 缓存、专家与 GPU 程序，并从 ring 0 驱动 GPU，通过 HTTP/SSE 提供 tokenization、batching 与 GPU 调度。设计目标面向 OS 级 RSI：Agent 可对运行中的系统修改参数、策略或整体 OS 镜像，且每次修改可回滚。README 给出在 NVIDIA RTX 5090 上的基准数据与可复现任务 ID，未提供安装说明。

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

- 内核从 ring 0 直接驱动 GPU，通过 HTTP/SSE 提供模型服务
- 16 个可插拔 OS Units，支持运行时替换参数与策略
- 变更控制器先写撤销步骤，失败的修改可回滚
- 统一 HTTP 调优接口列出并修改 58 个跨模块参数

## 适用场景

- 在 GPU 裸金属或 GPU 直通的 KVM 虚机上直接启动模型服务
- 让 Agent 自动试验并调优推理系统的参数与策略
- 在单张 32 GB 卡上运行多个模型并共享显存预算

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  Boot it on a GPU machine and it comes up serving models.
> L8: ModelOS is an operating system built for models, written in Rust. It has no
> L13: HTTP/SSE requests with tokenization, batching and GPU launch all on one core.

## 星数曲线

```mermaid
xychart-beta
    title "yunwei37/modelos 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 71 --> 121
    line [75, 92, 95, 98, 100, 104, 107, 108, 111, 112, 114, 115, 116, 117, 117]
```

2026-12-02 75 → 2026-12-31 117（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c41396e11193` · [字段定义](../../DATASET.md)*
