# lucialuka/OpenAssembler

⭐ 236 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/lucialuka/OpenAssembler) · 个人维护

**把 Python/CUDA ML 代码编译为 NVIDIA SASS/cubin 的编译器**

OpenAssembler 是面向 NVIDIA A100（SM80）的开源编译器，将 typed Python kernel、CUDA C/C++ 设备代码、PTX 与 PyTorch 模型仓库图编译为原生 SASS 与 cubin，经 CUDA 驱动加载执行。输入以受限编译契约为准，超出范围的代码被拒绝并给出源码行定位。提供 CLI（inspect/compile/run/cnr），执行后端可选 Modal、本地 Linux 或 SSH；macOS 经 Colima 本地编译。README 附带与 Inductor 的对比测试数据与文档索引。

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

- 支持 PTX、Python kernel、CUDA C/C++、PyTorch 模型仓库四类输入
- 输出原生 SM80 SASS 与 ELF cubin 容器，经 CUDA 驱动加载
- 执行后端支持 Modal、本地 Linux、SSH，macOS 经 Colima 编译
- CLI 提供 --discovery-assistant 模式（含 ollama）处理多文件仓库

## 适用场景

- 把 PyTorch 模型仓库编译为 A100 原生 kernel
- 无本地 GPU 时通过 Modal 或 SSH 远程编译运行
- 为 CUDA C/C++ 设备源码生成可执行的 cubin

## 场景标签

 · 领域:编译器/GPU 基础设施

## 证据(README 行号)

> L5: **Compile customized GPU kernels and Python model graphs directly to native NVIDIA SASS and cubins.**
> L7: OpenAssembler targets **NVIDIA A100 (`SM80`)**. Its native backend selects instructions,
> L90: Use `cnr` to compile and replay in one command (pass `--discovery-assistant local|ollama|nemotron|hybrid`

## 星数曲线

```mermaid
xychart-beta
    title "lucialuka/OpenAssembler 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 232 --> 237
    line [233, 234, 235, 236, 236]
```

2026-12-03 233 → 2027-01-01 236（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7ee6a795613d` · [字段定义](../../DATASET.md)*
