# mlcommons/mlperf_client

⭐ 100 · C++ · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/mlcommons/mlperf_client) · [官网](https://mlcommons.org/benchmarks/client/) · 组织维护

**测量 PC 端 ML 推理性能的基准测试工具**

MLCommons 维护的 MLPerf Client 基准，面向 Windows、macOS（另有 iOS 应用）的客户端设备，测量 AI 聊天、agent 工作流与图像生成等推理场景的性能。工具内置参考模型（Qwen、Phi、Llama、FLUX.2 等），支持 IHV 以 Execution Provider 形式接入自有推理栈；通过 JSON 配置文件定义场景与参数，以单一二进制分发，模型与数据按需下载，结果可导出 CSV，并提供数据完整性校验。命令行接口运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Qwen 3 8B、Phi 4 Mini、Llama 3.1 8B、FLUX.2 Klein 4B 等参考模型
- 支持 IHV 提供的 Execution Provider 与自定义模型格式
- JSON 配置文件定义场景、模型与迭代/预热参数
- 单一二进制分发，模型与数据按需下载并可校验 SHA256

## 适用场景

- 测量个人电脑在不同硬件软件配置下的推理性能
- 硬件厂商通过 Execution Provider 接入自有推理栈参与测试
- 对比基准结果时导出 CSV 数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: MLPerf Client is a benchmark for Windows and macOS, focusing on client form factors in ML inference scenarios like A
> L11: The MLPerf Client benchmark measures the performance of inference tasks on personal computers. It supports the foll
> L14: - Independent Hardware Vendors {IHVs} offer paths as Execution Providers, with their own custom model format and st

## 星数曲线

```mermaid
xychart-beta
    title "mlcommons/mlperf_client 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-09", "2026-12-20", "2026-12-24"]
    y-axis "stars" 95 --> 101
    line [96, 98, 99, 100, 100]
```

2026-11-25 96 → 2026-12-24 100（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6184ca47909c` · [字段定义](../../DATASET.md)*
