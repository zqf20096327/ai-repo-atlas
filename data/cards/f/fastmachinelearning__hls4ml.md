# fastmachinelearning/hls4ml

⭐ 2,260 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/fastmachinelearning/hls4ml) · [官网](https://fastmachinelearning.org/hls4ml) · 组织维护

**将机器学习模型转为 FPGA 固件实现，用于超低延迟推理**

Python 包，用高层综合（HLS）将开源机器学习框架的模型翻译为 FPGA 上的固件实现，面向超低延迟推理场景。转换时可配置 backend 参数，默认使用 AMD Vitis HLS，另支持 Catapult HLS、Altera HLS IP Gen 及已弃用的 Vivado HLS；支持 Keras 3 模型（需额外安装依赖与 JAX/TensorFlow/PyTorch 后端之一），并提供 profiling 额外依赖。起源于高能物理领域（如 CERN LHC 一级触发系统），文档与教程在独立站点提供，通过 PyPI 安装，引用条款要求同时引用相应论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将开源机器学习框架模型翻译为 HLS 固件实现
- 多后端支持：Vitis HLS（默认）、Catapult HLS、Altera HLS IP Gen、Vivado HLS
- 可转换 Keras 3 模型，配套 profiling 附加依赖
- 提供报告读取工具（hls4ml.report.read_vivado_report）

## 适用场景

- 在 FPGA 上部署超低延迟神经网络推理，如粒子物理触发系统
- 量子计算控制系统与核聚变反馈回路中的实时推理
- 卫星低功耗环境监测与生物医学信号处理（如心律失常分类）

## 场景标签

 · 领域:机器学习部署/硬件加速

## 证据(README 行号)

> L9: A package for machine learning inference in FPGAs. We create firmware implementations of machine learning algorithms
> L11: hls4ml is designed for ultra-low-latency inference on FPGAs. While it has strong roots in high-energy physics appli
> L48: We will build the project with the default Vitis backend, which uses AMD Vitis HLS. Vitis can be downloaded and ins

## 星数曲线

```mermaid
xychart-beta
    title "fastmachinelearning/hls4ml 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2221 --> 2263
    line [2224, 2225, 2227, 2229, 2230, 2232, 2234, 2236, 2237, 2240, 2241, 2242, 2246, 2247, 2250, 2251, 2253, 2254, 2255, 2257, 2258, 2260, 2260]
```

2026-11-27 2,224 → 2026-12-26 2,260（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2e2565da5b07` · [字段定义](../../DATASET.md)*
