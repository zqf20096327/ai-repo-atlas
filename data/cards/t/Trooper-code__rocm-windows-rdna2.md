# Trooper-code/rocm-windows-rdna2

⭐ 4 · PowerShell · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Trooper-code/rocm-windows-rdna2) · 个人维护

**帮 RX 6000 显卡用户在原生 Windows 上跑 PyTorch/llama.cpp ROCm**

非官方配置仓库：在 Windows 11 上让 AMD RDNA2（gfx1030，RX 6800 XT 已验证）通过 AMD ROCm nightly 构建运行 PyTorch 2.10 与 llama.cpp ROCm 版，无需 WSL、ZLUDA 或 HIP SDK。提供脚本下载并安装 nightly 运行时、GPU 检查脚本、Whisper 测试脚本，附基准数据、ROCm 与 Vulkan 对比、已知问题与多卡测试报告文档。仓库不含任何 AMD、PyTorch 或 llama.cpp 二进制，依赖官方来源且 nightly 可能变更或消失。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 原生 Windows 运行 ROCm，无需 WSL/ZLUDA/HIP SDK
- 脚本安装系统级运行时并提供 GPU 检查与 Whisper 测试
- 含 llama.cpp ROCm vs Vulkan 基准对比与已知问题文档
- 多卡测试报告文档供社区补充验证

## 适用场景

- 在 Windows 上用 RX 6000 显卡跑 PyTorch GPU 计算
- 在 GPU 上运行 llama.cpp 与 Whisper 做本地推理
- 查阅 ROCm 与 Vulkan 在 RDNA2 上的性能对比数据

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Run **PyTorch** and **llama.cpp** on AMD RDNA2 Radeon cards (RX 6800 XT, 6800, 6900 XT and friends) on **native Wind
> L44: This repo contains **no AMD, PyTorch or llama.cpp binaries**. The scripts download or copy from official sources, a

## 星数曲线

```mermaid
xychart-beta
    title "Trooper-code/rocm-windows-rdna2 星数(近 3 点)"
    x-axis ["2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7c3666eebfbb` · [字段定义](../../DATASET.md)*
