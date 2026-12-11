# lucialuka/OpenAssembler

⭐ 234 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/lucialuka/OpenAssembler) · 个人维护

**面向 ML 仓库的 GPU 编译器：生成 NVIDIA SASS 与 cubin**

将定制 GPU kernel 与 Python 模型图编译为原生 NVIDIA SASS 与 cubin，覆盖 PTX、@kernel 类型化 Python、CUDA C/C++ 设备源码与 PyTorch 仓库四类输入；编译产物经 CUDA driver 加载执行。原生后端自行完成指令选择、寄存器分配、依赖调度与机器码编码。提供交互式 shell，inspect/compile/run 工作流，支持 Modal、本地 Linux 或 SSH 后端。限制：仅面向 A100/SM80，不支持任意 Python 程序与超出 SM80 的架构。Apache 2.0 许可，通过 Homebrew 安装。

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

- 支持 PTX、@kernel Python、CUDA C/C++ 与 PyTorch 模型仓库四类输入
- 原生 SM80 后端完成指令选择、寄存器分配与机器码编码
- 支持 modal/local/SSH 三种编译与运行后端
- 提供 inspect/compile/run/cnr 命令行工作流并输出 SASS 清单与 manifest

## 适用场景

- 将现有 PyTorch 训练/推理仓库编译为 A100 原生 kernel
- 编译定制的 MMA 矩阵乘加 PTX kernel
- 无 NVIDIA 硬件时通过 Modal 完成编译与执行验证

## 场景标签

 · 领域:编译器/GPU 基础设施

## 证据(README 行号)

> L5: **Compile customized GPU kernels and Python model graphs to native NVIDIA SASS and cubins.**
> L87: >Most idiomatic PyTorch repositories (including training scripts, `nn.MultiheadAttention`, GQA, `Dropout`, `inplace

## 星数曲线

```mermaid
xychart-beta
    title "lucialuka/OpenAssembler 星数(近 4 点)"
    x-axis ["2026-11-14", "2026-11-27", "2026-12-04", "2026-12-11"]
    y-axis "stars" 220 --> 235
    line [221, 233, 234, 234]
```

2026-11-14 221 → 2026-12-11 234（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `feb1770708ae` · [字段定义](../../DATASET.md)*
