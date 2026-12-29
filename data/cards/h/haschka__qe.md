# haschka/qe

⭐ 40 · C · MIT · 推送 2026-12-22 · [GitHub](https://github.com/haschka/qe) · 个人维护

**面向单台 CPU 机器手工调优的 Qwen3.8 推理引擎**

针对一台 Intel Core Ultra 7 265 + 128 GB DDR5 无 GPU 的机器手工调优的 CPU-only 推理引擎，运行 Qwen3.8-Flash-Next。GGUF 读取、量化内核、路由、注意力索引、draft-head 循环、视觉塔与 HTTP 服务器均在本仓库内实现，仅链接 libpthread/libm/libdl。要求 Linux 单 NUMA 节点、AVX2+AVX-VNNI、约 95 GiB 空闲内存，并须在目标机器上以 -march=native 编译；调优结果不可移植，作者声明性能数字仅对该主机有效。提供 /v1/chat/completions 等 OpenAI 兼容路由、SSE 流式输出与图像理解。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 GGUF 读取、量化内核、视觉塔与 HTTP 服务器，不依赖 libggml
- 针对单台主机调优：P/E 核游标分配、int8 激活复用、专家桶化单趟遍历
- 启动时将约 87 GiB 权重全量驻留内存并 mlock，无 mmap 回退
- 提供 make decode/forward/score 等测量工具与 OpenAI 兼容 HTTP 路由

## 适用场景

- 在这台 128 GB 内存的 CPU 服务器上本地运行 Qwen3.8-Flash-Next
- 通过 OpenAI 兼容 API 为 agent 应用提供本地文本与图像理解服务
- 在自有 CPU 机器上复现测量流程（make alu/walk）评估内核表现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **A CPU-only inference engine for `Qwen3.8-Flash-Next`, hand-tuned to one machine:
> L168: Routes: `/health`, `/v1/models`, `/v1/chat/completions`, `/v1/completions`, and
> L136: - A C17 compiler and GNU make. No other dependency: no cmake, no curl, no

## 星数曲线

```mermaid
xychart-beta
    title "haschka/qe 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-28", "2026-12-29"]
    y-axis "stars" 9 --> 42
    line [11, 24, 30, 35, 36, 37, 38, 40, 40]
```

2026-12-06 11 → 2026-12-29 40（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `86c277f37479` · [字段定义](../../DATASET.md)*
