# NVIDIA/aerial-cuda-accelerated-ran

⭐ 844 · C++ · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/NVIDIA/aerial-cuda-accelerated-ran) · [官网](https://docs.nvidia.com/aerial/cuda-accelerated-ran/latest/index.html) · 组织维护

**面向开发者的 GPU 加速 5G/6G gNB 软件开发套件**

NVIDIA AI Aerial 组合中的开源 SDK，用于在 NVIDIA 加速计算平台上构建符合 3GPP 与 O-RAN 规范的 5G/6G gNB 软件。包含 CUDA 物理层 cuPHY（LDPC/Polar 编码、调制、MIMO、信道估计）、L2 调度器加速 cuMAC、面向 AI/ML 研究的 Python 绑定 pyAerial（可配合 TensorFlow 与 Sionna）、MATLAB 波形生成工具 5GModel，以及基于 Docker 的容器化开发环境；单元测试通过容器内 CTest 在带 NVIDIA GPU 的服务器上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPU 加速 5G 物理层（cuPHY）与 L2 调度器（cuMAC）
- pyAerial Python 绑定支持 AI/ML 研究并集成 TensorFlow/Sionna
- MATLAB 5G 波形生成与测试向量工具 5GModel
- 容器化开发部署环境，镜像由本仓库构建

## 适用场景

- 构建符合 3GPP/O-RAN 的 5G gNB 软件
- 用 pyAerial 做 5G 物理层 AI/ML 研究
- 生成 5G 测试向量进行一致性测试

## 场景标签

 · 领域:通信/无线接入网络

## 证据(README 行号)

> L1: # NVIDIA Aerial™ CUDA-Accelerated RAN
> L18: - **GPU-Accelerated 5G PHY (cuPHY)**: CUDA-based physical layer processing for 5G NR including channel coding (LDPC
> L22: - **Containerized Environment**: Docker-based development and deployment; the container image is built from this re

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/aerial-cuda-accelerated-ran 星数(近 19 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 422 --> 882
    line [460, 462, 464, 465, 468, 470, 475, 569, 660, 717, 735, 750, 769, 780, 796, 803, 821, 832, 844]
```

2026-11-21 460 → 2026-12-20 844（+384）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3eb115d33468` · [字段定义](../../DATASET.md)*
