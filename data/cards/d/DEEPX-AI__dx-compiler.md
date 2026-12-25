# DEEPX-AI/dx-compiler

⭐ 24 · Shell · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/DEEPX-AI/dx-compiler) · [官网](https://developer.deepx.ai/tech-docs/) · 组织维护

**面向 DEEPX NPU 开发者的 ONNX 到 .dxnn 模型编译器**

DXNN SDK 的编译器组件：读取 ONNX 模型，执行 INT8 量化并编译为可在 DEEPX NPU（如 DX-M1）上由 DX-RT 运行的 .dxnn 文件。提供 dxcom CLI 与 dx_com.compile() Python API 两种入口，支持单输入与多输入模型；量化精度不足时可配合 Q-Master 做量化感知训练，并可导出 HTML 编译报告。仅支持 x86_64 主机，需 DX-RT v3.5.0 以上运行产物。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ONNX 模型 INT8 量化并编译为 .dxnn 二进制
- CLI（dxcom）与 Python API（dx_com.compile）两种使用方式
- Q-Master 量化感知训练用于精度恢复
- --export_html 生成自包含编译报告

## 适用场景

- 把训练好的 ONNX 模型部署到 DEEPX DX-M1 等 NPU 上
- 为边缘设备推理做 INT8 量化
- 用 Python API 把模型编译集成进自动化流水线

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L10: DX-Compiler provides **DX-COM**, the compiler of the DXNN® SDK. It quantizes an ONNX model to INT8 and
> L11: compiles it into a `.dxnn` file that DX-RT runs on any DEEPX NPU. It is the host-side part of

## 星数曲线

```mermaid
xychart-beta
    title "DEEPX-AI/dx-compiler 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-26 24 → 2026-12-25 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f69c3ac3ef83` · [字段定义](../../DATASET.md)*
