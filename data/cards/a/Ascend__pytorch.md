# Ascend/pytorch

⭐ 628 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Ascend/pytorch) · [官网](https://www.hiascend.com/eng/developer/software/ai-frameworks/pytorch) · 组织维护 · 中文 README

**让 PyTorch 直接调用华为昇腾 NPU 的适配插件**

TorchNPU 是昇腾社区为 PyTorch 开发的深度学习适配插件，使 PyTorch 框架能直接调用 Ascend NPU。在继承复用上游 PyTorch 能力的基础上针对 NPU 做适配：基础算子覆盖、分布式训练（FSDP2、DTensor、集合通信原语）、图模式加速（动态图捕获+静态图优化，v2.6.0 起支持 NPUGraph 卸载）、profiling 与通信异常 WatchDog 监控。通过 pip 安装二进制或从源码编译，需先安装 CANN 软件包与 NPU 驱动固件。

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

- 支持 FSDP2 分布式训练加速及 DTensor、AllGather/AllReduce 等通信原语
- 图模式通过动态图捕获与静态图优化加速训练和推理，支持 NPUGraph 卸载执行
- 提供 profiling 与 WatchDog 实时监控通信异常的调试调优能力
- 单一源码树适配多个 PyTorch 版本，版本清单由 version.txt 声明

## 适用场景

- 在华为昇腾 NPU 硬件上运行和训练 PyTorch 模型
- 在 NPU 上进行分布式训练并调优通信与内存
- 将已有 PyTorch 模型迁移到昇腾设备上运行

## 场景标签

 · 领域:深度学习框架/硬件适配层

## 证据(README 行号)

> L29: As the core component of the Ascend for PyTorch community, **TorchNPU** is a deep learning adapter plugin developed
> L42: - **Distributed:** Supports accelerating distributed training with FSDP2. Core compute APIs support DTensor and col
> L63: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "Ascend/pytorch 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-23", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 612 --> 629
    line [613, 614, 615, 616, 619, 621, 622, 623, 624, 625, 627, 628]
```

2026-12-02 613 → 2027-01-01 628（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e795c9560a22` · [字段定义](../../DATASET.md)*
