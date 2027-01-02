# ai-z/ai-z

⭐ 11 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ai-z/ai-z) · [官网](https://www.ai-z.org/) · 组织维护

**Linux/Windows 终端面板：实时监控 CPU/NPU/GPU 并跑 AI 基准测试**

AI-Z 提供 Linux 终端仪表盘和实验性 Windows 11 桌面应用，实时显示 CPU/NPU/GPU 性能时间线，并运行 AI 相关基准测试。支持 AMD/Intel/NVIDIA 三家硬件，聚合 PCIe 带宽、显存控制器占用、核心利用率、磁盘、网络等多项指标；基准测试覆盖 CUDA、Vulkan、OpenCL 和 ONNX。安装方面提供 Ubuntu PPA、Debian .deb 包、免安装 tar 包和 Windows ZIP/安装包。Windows GUI 标注为实验性，功能仍在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 单应用聚合 PCIe 带宽、显存控制器、磁盘、网络等多项指标
- 基准测试覆盖 CUDA、Vulkan、OpenCL 和 ONNX
- 支持 AMD/Intel/NVIDIA 三家 GPU 的监控矩阵
- 提供 APT PPA、.deb、便携 tar 包与 Windows ZIP/安装包多种安装方式

## 适用场景

- 实时监控本机 GPU/CPU/NPU 的性能时间线
- 在多厂商 GPU 上运行 CUDA/Vulkan/OpenCL 基准测试对比
- 免 sudo 便携方式运行硬件监控工具

## 场景标签

 · 领域:系统监控/硬件基准测试

## 证据(README 行号)

> L7: AI-Z provides a Linux terminal dashboard and an experimental Windows 11 desktop app for real-time monitoring of CPU/
> L61: - Portable on Windows 11 x64: extract the entire ZIP and run `ai-z.exe` to open the **experimental GUI**. Its inter

## 星数曲线

```mermaid
xychart-beta
    title "ai-z/ai-z 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-31 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e0ed0c28005c` · [字段定义](../../DATASET.md)*
