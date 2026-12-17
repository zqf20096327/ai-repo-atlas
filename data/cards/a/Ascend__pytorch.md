# Ascend/pytorch

⭐ 623 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Ascend/pytorch) · [官网](https://www.hiascend.com/eng/developer/software/ai-frameworks/pytorch) · 组织维护 · 中文 README

**让 PyTorch 直接调用华为昇腾 NPU 的适配插件**

TorchNPU 是 Ascend for PyTorch 社区的深度学习适配插件，使 PyTorch 框架直接调用 Ascend NPU 硬件。功能覆盖基础算子支持、分布式训练加速（FSDP2、DTensor、集合通信原语）、图模式加速训练与推理、profiling 性能分析与通信异常监控、虚拟内存管理等模块。单一代码树适配多个 PyTorch 版本，需配合 CANN 软件包与 NPU 驱动固件运行，提供 pip 二进制与源码编译两种安装方式。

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

- 支持 FSDP2 分布式训练加速与 DTensor、集合通信原语
- 图模式通过动态图捕获+静态图优化加速训练与推理，支持 NPUGraph 下沉执行
- 提供 profiling 与 WatchDog 实时监控通信异常
- 单一代码树适配多个 PyTorch 版本，版本声明集中于 version.txt

## 适用场景

- 在昇腾 NPU 硬件上迁移和训练 PyTorch 模型
- 在 NPU 上加速分布式训练与推理
- 分析模型在 NPU 上的计算、通信与内存占用

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L29: As the core component of the Ascend for PyTorch community, **TorchNPU** is a deep learning adapter plugin developed
> L43: - **Graph Mode:** Significantly accelerates model training and inference through "dynamic graph capture + static gr

## 星数曲线

```mermaid
xychart-beta
    title "Ascend/pytorch 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 607 --> 624
    line [608, 609, 610, 609, 611, 612, 613, 614, 615, 616, 619, 621, 622, 623, 623]
```

2026-11-18 608 → 2026-12-17 623（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `2bca2947edf7` · [字段定义](../../DATASET.md)*
