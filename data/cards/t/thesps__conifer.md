# thesps/conifer

⭐ 65 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/thesps/conifer) · 组织维护

**将提升决策树编译为 FPGA 固件的低延迟推理工具**

Conifer 将训练好的 BDT 模型转换为多种 FPGA 语言代码，用于极端低延迟推理。前端支持 scikit-learn、xgboost、ONNX、TMVA、ydf 等训练框架；后端可生成 Xilinx HLS、VHDL、C++、Python 代码，并提供可复用的 FPU IP 核。构建固件需 Xilinx HLS 工具与 Vivado；pypi 可直接安装，后端仿真另需 JSON 头文件与任意精度头文件。主要应用于粒子物理触发、探测器读出与医学影像设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 BDT 转换为 Xilinx HLS/VHDL/C++ 等多种 FPGA 后端代码
- FPU IP 核可在不重建 bitstream 的情况下切换不同 BDT 配置
- 支持 scikit-learn、xgboost、ONNX、TMVA、ydf 转换器
- 部分开发板提供预编译 FPU bitfile 下载

## 适用场景

- 将 ATLAS 量能器 tau 触发等低延迟 BDT 部署到 FPGA
- 探测器前端 ASIC 外围 eFPGA 中的数据过滤
- 在手术成像设备上以 FPGA 部署分割模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: Conifer translates trained Boosted Decision Trees to FPGA firmware for extreme low latency inference.
> L19: Conifer converts from popular BDT training frameworks, and can emit code projects in different FPGA languages.
> L29: - Xilinx HLS - for best results use latest Vitis HLS, but Vivado HLS is also supported (conifer uses whichever is o

## 星数曲线

```mermaid
xychart-beta
    title "thesps/conifer 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 63 --> 66
    line [65, 64, 65, 65]
```

2026-11-27 65 → 2026-12-26 65（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a46c87640a96` · [字段定义](../../DATASET.md)*
