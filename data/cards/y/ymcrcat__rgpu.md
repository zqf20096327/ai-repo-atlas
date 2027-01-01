# ymcrcat/rgpu

⭐ 84 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ymcrcat/rgpu) · [官网](https://rgpu.dev) · 个人维护

**让无 CUDA 的本地 Python 调用远程 NVIDIA GPU 执行 PyTorch**

rGPU 将 GPU 计算放在远程 NVIDIA 机器上运行，客户端应用留在本地（如无 CUDA 的 Mac）。提供两条路径：一是 PyTorch 设备，程序通过 `device="rgpu"` 经 TCP 执行 torch 操作，用 `pip install rgpu` 安装并以 `rgpu-run` 经 SSH 建立隧道；二是 CUDA shim，为已有 Linux CUDA 程序（含原生 CUDA PyTorch）提供 libcuda、CUDA Runtime、cuBLAS、cuBLASLt、cuDNN 转发。协议不加密不认证，需绑定 localhost 并走 SSH 防火墙限制端口。文档以 Fumadocs 站点提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PyTorch 自定义设备：`device="rgpu"` 经 TCP 在远程 GPU 执行 torch 操作
- CUDA shim：为现有 Linux CUDA 程序转发 libcuda/CUDA Runtime/cuBLAS/cuDNN
- 通过 rgpu-run 经 SSH 隧道连接远程服务器
- 实验性 CUDA 13.2 运行时支持（RGPU_CUDA13=ON）

## 适用场景

- 在无 CUDA 安装的 Mac 上运行 PyTorch 训练/推理，GPU 在租用的远程机器
- 让已有 Linux CUDA 二进制不改代码地跑在远程 GPU 上
- 通过 CUDA shim 在 Mac 的 Linux 容器中运行 Ollama/llama.cpp

## 场景标签

 · 领域:开发工具/GPU 计算

## 证据(README 行号)

> L5: rGPU runs GPU work on a remote NVIDIA machine while the application stays on
> L10: |PyTorch device|PyTorch programs that can opt into an `rgpu` device|`torch` operations over TCP|

## 星数曲线

```mermaid
xychart-beta
    title "ymcrcat/rgpu 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-13", "2026-12-18", "2027-01-01"]
    y-axis "stars" 80 --> 85
    line [81, 82, 83, 84, 84]
```

2026-12-02 81 → 2027-01-01 84（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e69078487c71` · [字段定义](../../DATASET.md)*
