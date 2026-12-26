# triton-inference-server/server

⭐ 11,226 · Python · BSD-3-Clause · 推送 2026-12-24 · [GitHub](https://github.com/triton-inference-server/server) · [官网](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/index.html) · 组织维护

**模型推理服务运行时：部署多框架模型并提供推理 API**

开源推理服务软件：将来自 TensorRT、PyTorch、ONNX、OpenVINO、Python、RAPIDS FIL 等框架的模型部署为服务，通过 HTTP/REST 与 gRPC 协议（基于 KServe 协议）对外提供推理。支持并发模型执行、动态批处理、序列批处理、模型 Ensembling/BLS 流水线，提供 GPU 利用率、吞吐与延迟指标。运行于 NVIDIA GPU、x86/ARM CPU 与 AWS Inferentia，覆盖云、数据中心、边缘与嵌入式设备；可用 C API/Java API 进程内嵌入，可自定义 backend，推荐以 Docker 镜像部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多框架后端（TensorRT/PyTorch/ONNX/OpenVINO/Python/RAPIDS FIL）
- HTTP/REST 与 gRPC 推理协议（KServe 协议）及 Python/C++/Java 客户端库
- 动态批处理、Ensembling/BLS 流水线与自定义 Backend API
- GPU 利用率、吞吐、延迟等服务指标

## 适用场景

- 在生产环境以 API 形式部署深度学习模型
- 多模型共享 GPU 资源并做动态批处理
- 在边缘/嵌入式设备（Jetson）上运行推理服务
- 以 Docker/Kubernetes 部署模型服务集群

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: Triton Inference Server is an open source inference serving software that
> L42: - [HTTP/REST and GRPC inference
> L90: The recommended way to build and use Triton Inference Server is with Docker

## 星数曲线

```mermaid
xychart-beta
    title "triton-inference-server/server 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 11158 --> 11232
    line [11164, 11165, 11166, 11172, 11176, 11178, 11183, 11184, 11185, 11191, 11197, 11196, 11198, 11205, 11208, 11210, 11213, 11216, 11219, 11220, 11222, 11224, 11226, 11226]
```

2026-11-27 11,164 → 2026-12-26 11,226（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ae032d80e1ba` · [字段定义](../../DATASET.md)*
