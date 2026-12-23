# nodus-compute/open-vgpu

⭐ 6 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/nodus-compute/open-vgpu) · [官网](https://nodus-compute.ai) · 组织维护

**为 GPU 所有者提供本地 GPU 虚拟化切片与 AI 训练推理编排**

Nodus Compute 开源的 GPU 虚拟化与本地 AI 编排工具，以 CLI 形式运行于任意带 NVIDIA GPU 的 Linux 机器。核心是软件级 VRAM 切片：通过拦截 8 个 CUDA 分配 API 实现 VRAM 精确配额（零 CUDA 头文件，开销约 0.08%），并管理硬件 MIG 分区。提供本地 PyTorch 训练容器、vLLM/SGLang 推理服务启动、SQLite 生成号租约与崩溃恢复、本地 Web 控制台与 Kubernetes Pod 生成。全部功能 100% 离线可用、无需账号；注册后可将空闲 GPU 接入免费的 Nodus Fabric 平台获得空闲算力收益。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 软件级 VRAM 精确切片：拦截 8 个 CUDA 分配 API，附加开销约 0.08%
- 硬件 NVIDIA MIG 分区拆分与重置（A100/H100/B200）
- 一条命令启动 vLLM/SGLang 推理与隔离 PyTorch 训练容器
- Python 3.11+ 标准库零外部依赖，含本地 Web 控制台与 Kubernetes Pod 生成

## 适用场景

- 在单机上将一张 NVIDIA GPU 按 VRAM 配额分给多个训练/推理任务
- 本地离线运行 vLLM/SGLang 推理服务
- 对 MIG-capable GPU 做硬件分区的拆分与重置管理
- 将空闲 GPU 算力接入 Fabric 平台换取收益

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L7: # Open-source GPU virtualization & local AI orchestration
> L60: |**CLI (`open-vgpu`)**|Inventory, local PyTorch training, vLLM/SGLang serving, MIG splits, and cloud burst|`open-vg
> L68: - **One-command local inference.** Launch digest-pinned **vLLM** or **SGLang** servers bound to loopback with read-

## 星数曲线

```mermaid
xychart-beta
    title "nodus-compute/open-vgpu 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 2 --> 7
    line [3, 4, 3, 4, 5, 6, 6]
```

2026-12-12 3 → 2026-12-23 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `75e37b213f89` · [字段定义](../../DATASET.md)*
