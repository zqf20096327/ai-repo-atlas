# lucialuka/OpenAssembler

⭐ 234 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/lucialuka/OpenAssembler) · 个人维护

**把 Python/CUDA ML 仓库编译为 NVIDIA SASS/cubin 的编译器**

OpenAssembler 是面向 A100/SM80 的 GPU 编译器：读取 PTX、@kernel 标注的 Python 内核、CUDA C/C++ 设备代码与 PyTorch 模型仓库，经 PTX 中间层由自研后端生成 SASS 与 cubin，通过 CUDA 驱动加载执行；提供 inspect/compile/run/cnr 交互式 CLI，后端可选 Modal、本地或 SSH。README 声明仅支持有界编译契约，任意 Python 程序及 SM80 以外架构不支持；macOS 仅支持本地编译，GPU 执行需经 Modal 或 SSH。Apache 2.0 许可。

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

- 读取 PTX、@kernel Python、CUDA C/C++ 与 PyTorch 模型仓库并编译为 SASS/cubin
- 提供 inspect/compile/run/cnr 交互式 CLI，后端支持 Modal、本地与 SSH
- 模型编译捕获 CPU PyTorch 图（torch FX）并生成原生内核
- README 给出 20 项 A100 测量结果与对比数据

## 适用场景

- 为 A100 上的 LLM 训练/推理编译自定义 GPU 内核
- 把现有 PyTorch 模型仓库编译为原生内核后运行
- 没有 GPU 时通过 Modal 远程完成编译与执行

## 场景标签

 · 领域:机器学习基础设施/编译器

## 证据(README 行号)

> L5: **Compile customized GPU kernels and Python model graphs to native NVIDIA SASS and cubins.**
> L42: directory: `inspect`, `compile --backend modal --verify`, then
> L54: Local Linux supports compilation and execution with the required CUDA toolkit,

## 星数曲线

```mermaid
xychart-beta
    title "lucialuka/OpenAssembler 星数(近 4 点)"
    x-axis ["2026-11-14", "2026-11-27", "2026-12-04", "2026-12-06"]
    y-axis "stars" 220 --> 235
    line [221, 233, 234, 234]
```

2026-11-14 221 → 2026-12-06 234（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `8d43348924c6` · [字段定义](../../DATASET.md)*
