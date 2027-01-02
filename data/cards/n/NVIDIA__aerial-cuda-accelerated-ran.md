# NVIDIA/aerial-cuda-accelerated-ran

⭐ 933 · C++ · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/NVIDIA/aerial-cuda-accelerated-ran) · [官网](https://docs.nvidia.com/aerial/cuda-accelerated-ran/latest/index.html) · 组织维护

**在 NVIDIA GPU 平台构建 5G/6G gNB 软件的 SDK**

NVIDIA Aerial CUDA-Accelerated RAN 是构建符合 3GPP 与 O-RAN 规范的 5G/6G gNB 软件的 SDK，属 NVIDIA AI Aerial 组合的一部分。包含基于 CUDA 的 5G 物理层处理（LDPC/Polar 编码、调制、MIMO、信道估计）、L2 MAC 调度器加速、面向 AI/ML 研究的 Python 绑定 pyAerial（可与 TensorFlow/Sionna 集成）、基于 MATLAB 的 5G 波形生成与测试向量工具，以及 Docker 容器化开发部署环境。测试需在配备 NVIDIA GPU 的服务器容器内通过 CTest 运行；项目当前不接受社区贡献。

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

- cuPHY：CUDA 实现的 5G NR 物理层处理（LDPC/Polar、MIMO、信道估计）
- cuMAC：L2 MAC 调度器资源分配加速
- pyAerial：Python API，支持与 TensorFlow/Sionna 集成做 AI/ML 研究
- Docker 容器化环境，镜像由本仓库构建

## 适用场景

- 在 NVIDIA GPU 服务器上开发与测试 5G gNB 物理层/调度层软件
- 用 pyAerial 做 5G 物理层相关的 AI/ML 研究
- 生成符合 3GPP 规范的 5G 波形测试向量

## 场景标签

 · 领域:电信/无线网络基础设施

## 证据(README 行号)

> L17: The **Aerial CUDA-Accelerated RAN** SDK includes:
> L19: - **GPU-Accelerated 5G PHY (cuPHY)**: CUDA-based physical layer processing for 5G NR including channel coding (LDPC
> L53: The control-plane (cuPHY-CP) unit and integration tests run with CTest inside the container, on a server with an

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/aerial-cuda-accelerated-ran 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 422 --> 978
    line [468, 470, 475, 569, 660, 717, 735, 750, 769, 780, 796, 803, 821, 832, 844, 855, 864, 877, 888, 906, 912, 917, 920, 930, 932, 932]
```

2026-12-03 468 → 2027-01-02 932（+464）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `02a0ce854b5b` · [字段定义](../../DATASET.md)*
