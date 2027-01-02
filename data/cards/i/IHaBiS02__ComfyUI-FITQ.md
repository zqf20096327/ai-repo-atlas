# IHaBiS02/ComfyUI-FITQ

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/IHaBiS02/ComfyUI-FITQ) · 个人维护 · 中文 README

**ComfyUI 自定义节点：为 DiT/文本编码器提供 FITQ 低比特量化**

以 ComfyUI 自定义节点形式分发，实现 FITQ 1.0 与 2.0 编解码（0.5–6.0 bpw，共 22 种码），提供 SM80/SM86+ CUDA 推理 kernel（经 PyTorch 自带 libnvrtc 编译，Windows 无需 nvcc/Visual Studio）、GPU 尾咬 trellis 编码器与 Block LDLQ/GPTAQ 离线量化脚本。面向使用 ComfyUI 运行扩散模型的用户：通过脚本量化检查点后经标准 ComfyUI 加载器读取，也可输出原生 ComfyUI W3A8–W6A8 检查点。支持 auto-budget 混合精度、多架构自动检测，旧款/非 CUDA 主机回退 PyTorch eager。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FITQ 1.0/2.0 编解码覆盖 0.5–6.0 bpw 共 22 种码
- 零 nvcc 的 SM80/SM86+ CUDA kernel（libnvrtc→CUBIN），Linux/Windows 可用
- 离线量化 CLI 含 quality/balanced/compact/ultra/extreme 预设与敏感性引导 auto-budget
- 可产出原生 ComfyUI AsymW4A8Int8Layout 检查点，推理无需自定义节点

## 适用场景

- 在显存受限的 GPU 上加载低比特量化的 DiT 检查点
- 为 ComfyUI 离线量化扩散模型与文本编码器
- 按目标 bpw 做敏感度分配的混合精度量化

## 场景标签

`图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L1: # ComfyUI-FITQ
> L5: Standalone ComfyUI custom node, SM80/SM86+ CUDA inference kernels, GPU tail-biting trellis encoders, and Block LDLQ 
> L12: - **Zero-`nvcc` Cross-Platform SM80/SM86+ CUDA Runtime (Linux & Windows)**: Compiles `.cu` kernels via PyTorch's bu

## 星数曲线

```mermaid
xychart-beta
    title "IHaBiS02/ComfyUI-FITQ 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-31 15 → 2027-01-02 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d7540e1c0243` · [字段定义](../../DATASET.md)*
