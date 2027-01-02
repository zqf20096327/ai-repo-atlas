# selimsengil/ssdamn

⭐ 39 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/selimsengil/ssdamn) · 个人维护

**在单张 16GB 显卡+少量内存的 PC 上本地运行超大 MoE 模型**

从 Basalt 引擎分叉出的本地 LLM 推理运行时，针对 RAM 不足的 PC 重写了 decode 路径：放不进显卡和内存的专家权重留在 NVMe SSD 上，同时调度显卡、内存、CPU 与磁盘取回。新增 --low-ram 模式与直写显存的 direct path（Linux 用 io_uring+内核模块，Windows 用 I/O ring），并附 OpenAI/Anthropic 兼容 API 与 web 控制台。基准来自单台 RTX 5070 Ti 机器，部分数字为模拟或未测；direct path 需 root 并加载内核模块。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- --low-ram：SSD 上的专家边落盘边计算，预取下一层候选专家
- direct path：NVMe 经 io_uring/I/O ring 直写 GeForce 显存，绕过 RAM
- 提供 OpenAI 与 Anthropic 兼容的本地 API 及 web 控制台
- 兼容 Basalt 的全部命令、配置、API 与模型包

## 适用场景

- 在 16GB 显卡、16-64GB 内存的 PC 上本地运行 DeepSeek-V4.1-Flash 等大 MoE 模型
- 长文本离线推理，吞吐高于上游 Basalt
- 通过兼容 API 在本地硬件上服务 LLM 应用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L2:  Big models on a gaming PC: one 16 GB card, the RAM you have, and the rest straight from the SSD.
> L111: For DeepSeek the script first sets up the direct path (it asks for `sudo`, and falls back to `--low-ram` alone whe
> L118: All of Basalt's commands, configuration and API are unchanged (`bin/ssdamn` and `bin/basalt` are the same program)

## 星数曲线

```mermaid
xychart-beta
    title "selimsengil/ssdamn 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 20 --> 39
    line [21, 23, 26, 34, 35, 38, 38]
```

2026-12-26 21 → 2027-01-02 38（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `188d45a68407` · [字段定义](../../DATASET.md)*
