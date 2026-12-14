# argonautlabsai/argodrive

⭐ 12 · Python · MIT · 推送 2026-11-08 · [GitHub](https://github.com/argonautlabsai/argodrive) · [官网](https://argonautlabs.ai/#argodrive) · 组织维护

**从 SSD 流式运行超大 MoE 模型的布局、调度与基准监测工具集**

面向在 128 GB 内存 Apple silicon 笔记本上本地运行 518 GB–1.44 TB 量化 MoE 模型的场景：主干驻留内存、被路由专家从 NVMe 流式读取，并把每次专家读取按实测速率拆分到多块磁盘的字节相同副本上。仓库提供方法说明、三个 ds4/deltafin 分支（含可复现构建说明）、逐盘读取时序与延迟测量工具（k3-diskscope、k3-drive-ceiling.py），以及一个 Mac beta 监测与分析应用（ad-hoc 签名、非公证、不含模型权重）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多盘拆分读取：按设备实测速率将专家读取切分到内部 SSD 与外接 NVMe 副本
- 仅读取路由器实际选中的专家（如 V4.1 每层 384 选 187）
- 提供 ds4-argodrive 分支的源码构建路径（Apple silicon 上构建 ds4 与 ds4-bench）
- 监测 beta：查看已连接磁盘、内存、活动并对比保存的基准运行

## 适用场景

- 在内存有限的 Mac 上从 SSD 流式运行超大 MoE 模型
- 外接多块 NVMe 硬盘以缩短每层最慢读取时间
- 测量并分析逐盘读取吞吐与延迟以定位瓶颈

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Layout, balancer and instruments for running mixture-of-experts models from SSDs.**
> L122: ## The engine branch
> L154: Measurement instruments for SSD-streamed mixture-of-experts inference. These

## 星数曲线

```mermaid
xychart-beta
    title "argonautlabsai/argodrive 星数(近 5 点)"
    x-axis ["2026-10-18", "2026-12-02", "2026-12-04", "2026-12-12", "2026-12-14"]
    y-axis "stars" 5 --> 13
    line [6, 10, 11, 12, 12]
```

2026-10-18 6 → 2026-12-14 12（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `e0c7545f0ecf` · [字段定义](../../DATASET.md)*
