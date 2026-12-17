# lucialuka/OpenAssembler

⭐ 234 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/lucialuka/OpenAssembler) · 个人维护

**将 ML 仓库编译为 NVIDIA SASS/cubin 的 GPU 编译器**

OpenAssembler 是一个面向 ML 仓库的开源编译器：接受 PTX、带 @kernel 装饰器的 Python 内核、CUDA C/C++ 设备源码与 PyTorch 模型图，统一 lowering 到 PTX 后由自研 SM80 后端选择指令、分配寄存器、调度依赖并编码为 SASS/cubin，通过 CUDA 驱动加载执行。提供交互式 shell 与 inspect/compile/run 工作流，支持 modal、local、SSH 三种后端。限制：仅支持 A100/SM80，采用有界编译契约，不支持任意 Python 程序与 SM80 之外架构。Apache 2.0，Python 3.12+，Linux/macOS。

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

- 将 Python 模型图、@kernel Python 与 CUDA C/C++ 编译为原生 SASS/cubin
- 自研 SM80 后端完成指令选择、寄存器分配与依赖调度
- 支持 modal/local/SSH 三种执行后端，macOS 经 Colima 本地编译
- 提供 inspect/compile/run/cnr 命令行工作流与 torch FX 图捕获

## 适用场景

- 为 LLM 训练/推理仓库生成定制 GPU 内核
- 在没有本地 GPU 时通过 Modal 在 A100 上编译验证内核
- 将 PyTorch C++ 扩展的 .cu 设备代码编译为可执行 cubin

## 场景标签

 · 领域:ML 编译器/GPU 基础设施

## 证据(README 行号)

> L5: **Compile customized GPU kernels and Python model graphs to native NVIDIA SASS and cubins.**
> L7: OpenAssembler targets **A100 / SM80**. Its native backend selects instructions,
> L42: directory: `inspect`, `compile --backend modal --verify`, then
> L53: Choose one backend: `modal`, `local`, or an SSH destination such as `user@host`.

## 星数曲线

```mermaid
xychart-beta
    title "lucialuka/OpenAssembler 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-27", "2026-12-04", "2026-12-17"]
    y-axis "stars" 220 --> 235
    line [221, 233, 234, 234]
```

2026-11-18 221 → 2026-12-17 234（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `cbb043f2ecc0` · [字段定义](../../DATASET.md)*
