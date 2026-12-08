# lucialuka/OpenAssembler

⭐ 234 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/lucialuka/OpenAssembler) · 个人维护

**ML 仓库编译器：将 Python/CUDA 编译为 NVIDIA SASS 与 cubin**

面向 ML 仓库的开源编译器：读取 PTX、@kernel Python 核与 CUDA C/C++ 设备代码，经原生 SM80 后端选择指令、分配寄存器、调度依赖并编码 GPU 机器码，输出 SASS 列表与 cubin；也支持零配置发现 PyTorch 模型图并生成原生内核。以交互式 shell/CLI 提供 inspect/compile/run/cnr 工作流，后端可选 Modal、本地 Linux（需 CUDA toolkit、驱动与 A100）或 SSH。限制于有界编译契约：不支持任意 Python 程序与 SM80 以外架构。Apache 2.0，Linux/macOS。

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

- 将 Python 模型图、PTX、CUDA C/C++ 编译为原生 SASS 与 cubin
- 提供 inspect→compile→run→cnr 的交互式 shell 与 CLI 工作流
- 支持 Modal、本地 Linux 与 SSH 三种执行后端
- README 报告 20 个用例中 19 个快于 TorchInductor/Triton（1.3–5.0×）

## 适用场景

- 为 A100 上的 LLM 训练与推理生成定制 GPU 内核
- 将现有 PyTorch 仓库编译为原生内核以运行
- 无 GPU 时通过 Modal 云端编译并验证内核

## 场景标签

 · 领域:机器学习基础设施/编译器工具链

## 证据(README 行号)

> L5: **Compile customized GPU kernels and Python model graphs to native NVIDIA SASS and cubins.**
> L7: OpenAssembler targets **A100 / SM80**. Its native backend selects instructions,
> L110: PTX, typed Python and CUDA source converge on PTX before OpenAssembler's SM80

## 星数曲线

```mermaid
xychart-beta
    title "lucialuka/OpenAssembler 星数(近 4 点)"
    x-axis ["2026-11-14", "2026-11-27", "2026-12-04", "2026-12-08"]
    y-axis "stars" 220 --> 235
    line [221, 233, 234, 234]
```

2026-11-14 221 → 2026-12-08 234（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2eba641b8e62` · [字段定义](../../DATASET.md)*
