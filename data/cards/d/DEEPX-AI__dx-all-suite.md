# DEEPX-AI/dx-all-suite

⭐ 80 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/DEEPX-AI/dx-all-suite) · [官网](https://developer.deepx.ai/) · 组织维护

**DEEPX NPU 边缘 AI 工具链套件：编译量化 ONNX 并部署到 NPU**

DX-AllSuite 将 DXNN SDK 各组件整合为版本对齐的环境，覆盖模型优化、应用开发与边缘部署流程：ONNX 模型经 DX-COM 编译并 INT8 量化为 .dxnn（Q-Lite/Q-Pro/Q-Master 三档），由 DX-RT 在目标端通过 C++/Python API 运行，DX-STREAM 提供 GStreamer 视觉管线组件，DX-APP 提供现成应用，另含驱动/固件、预编译模型库 DX-ModelZoo 与 Kubernetes 设备插件。主机 x86_64 编译，目标端支持 x86_64/aarch64，需安装 DEEPX NPU 硬件；软件本体为专有许可，提供给 DEEPX NPU 客户使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DX-COM 编译 ONNX 并三档量化生成 .dxnn 文件
- 同一 .dxnn 可在 x86_64 PC 或 Arm NPU 板上运行
- 提供 Python/C++ API、Docker 镜像与 Kubernetes 设备插件
- Ultralytics YOLO 支持 format=deepx 直接导出

## 适用场景

- 把 ONNX 模型量化编译后在 DEEPX NPU 上部署推理
- 用 GStreamer 搭建多路视频流 AI 管线
- 在 Kubernetes 集群中按资源请求方式调度 NPU
- 从 DX-ModelZoo 下载带精度/性能数据的预编译模型

## 场景标签

`模型量化` `推理引擎` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L12: DX-AllSuite combines the **DXNN® SDK** into one version-aligned environment for model optimization,
> L15: **Model** (ONNX from PyTorch, TensorFlow, … or DX-ModelZoo) → **Optimize** (DX-COM) → **Build & Run** (DX-RT, DX-ST
> L157: |**DX-Compiler** (DX-COM)|Compiles ONNX models into NPU-ready `.dxnn` files (`dxcom`, INT8 quantization)|Host|`dx-

## 星数曲线

```mermaid
xychart-beta
    title "DEEPX-AI/dx-all-suite 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-18", "2026-11-20", "2026-12-11"]
    y-axis "stars" 76 --> 81
    line [77, 78, 79, 80, 80]
```

2026-11-12 77 → 2026-12-11 80（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1841b370c5e6` · [字段定义](../../DATASET.md)*
