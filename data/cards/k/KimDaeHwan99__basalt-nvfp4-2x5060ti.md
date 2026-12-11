# KimDaeHwan99/basalt-nvfp4-2x5060ti

⭐ 5 · 推送 2026-11-02 · [GitHub](https://github.com/KimDaeHwan99/basalt-nvfp4-2x5060ti) · 个人维护

**在双 RTX 5060 Ti 上运行 Qwen3.8 NVFP4 的实测配置参考**

一份经实测验证的部署配置文档：在 2× RTX 5060 Ti 16 GB + 64 GB RAM 的桌面平台上，通过 Basalt 引擎运行 Qwen3.8-Flash-Next 的 NVFP4 打包文件。核心机制是专家张量常驻显存与锁页内存（peer-exclusive、resident-experts），使 SSD 不参与分层读取。文档给出 basalt-serve.json 各项设置的理由、BIOS/内存超频参数、每次开机的 GPU 调频 systemd 单元、OS 层面释放内存的改动，以及解码/预填速度与 103.7K 上下文零拒绝的基准数据。作者声明数字随硬件与引擎版本而异，仅供参照。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家张量全量驻留显存与锁页 RAM，SSD 不作分层
- 逐项解释 basalt-serve.json 配置（含 CUDA OOM 规避项 peer-prefill-rows: 0）
- 提供 GPU 调频（NVML via Python ctypes）与 BIOS/OS 释放内存清单
- 附 IQ3_S 与 NVFP4 打包的基准对比及 318 次真实 agent 请求统计

## 适用场景

- 在双 5060 Ti 16 GB 机器上本地部署 Qwen3.8 NVFP4 时参照此配置
- 为长上下文 agentic 工作流调优 Basalt 引擎参数
- 排查 64 GB RAM 下 NVFP4 打包装不下或 OOM 的问题

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A measured, working configuration for running the **NVFP4** Basalt pack of Qwen3.8-Flash-Next (122 GiB file, 63.3 Gi
> L7: Shared as a reference. Your numbers will differ with other hardware, engine commits and workloads.

## 星数曲线

```mermaid
xychart-beta
    title "KimDaeHwan99/basalt-nvfp4-2x5060ti 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-06", "2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-11-30 3 → 2026-12-11 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `f90278d31bb1` · [字段定义](../../DATASET.md)*
