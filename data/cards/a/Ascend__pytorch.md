# Ascend/pytorch

⭐ 625 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/Ascend/pytorch) · [官网](https://www.hiascend.com/eng/developer/software/ai-frameworks/pytorch) · 组织维护 · 中文 README

**让 PyTorch 直接调用昇腾 NPU 的适配插件**

TorchNPU 是昇腾为 PyTorch 社区维护的深度学习适配插件，使 PyTorch 框架可直接调用 Ascend NPU。功能模块覆盖基础算子计算、分布式训练（FSDP2、DTensor、AllGather/AllReduce 等通信原语）、图模式加速与 NPUGraph 下推执行，以及 profiling 与通信异常监控调试。通过 version.txt 声明适配的多个 PyTorch 版本，提供二进制 pip 安装与源码编译两种途径，运行前需安装 CANN 软件包与 NPU 驱动固件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 FSDP2 分布式训练与 DTensor、AllReduce 等通信原语
- 图模式通过动态图捕获+静态图优化加速训练与推理（v2.6.0+）
- 支持 profiling 分析计算/通信/内存与 WatchDog 通信异常监控
- 单一源码树适配多个 PyTorch 版本，版本清单由 version.txt 声明

## 适用场景

- 在昇腾 NPU 上运行和迁移 PyTorch 模型训练
- 在 NPU 集群上进行分布式训练加速
- 对 NPU 上的训练任务做性能 profiling 与调试

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L29: As the core component of the Ascend for PyTorch community, **TorchNPU** is a deep learning adapter plugin developed
> L43: - **Graph Mode:** Significantly accelerates model training and inference through "dynamic graph capture + static gr

## 星数曲线

```mermaid
xychart-beta
    title "Ascend/pytorch 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 610 --> 626
    line [611, 612, 613, 614, 615, 616, 619, 621, 622, 623, 624, 625, 625]
```

2026-11-28 611 → 2026-12-27 625（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `75a94cf572e7` · [字段定义](../../DATASET.md)*
