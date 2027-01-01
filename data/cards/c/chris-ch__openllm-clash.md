# chris-ch/openllm-clash

⭐ 6 · Haskell · MIT · 推送 2026-12-29 · [GitHub](https://github.com/chris-ch/openllm-clash) · 个人维护

**在小型 FPGA 上以 Haskell/Clash 实现的 Qwen3-1.7B 本地推理芯片设计**

将 Qwen3-1.7B（含 thinking mode、8K 上下文）编译为 AMD Kria KR260 开发板（约 $350）上的芯片设计，硬件部分以 Clash（Haskell 编译到 Verilog）编写，4-bit 权重与 INT8 激活、仅整数运算，占用约三分之一 LUT 与一半 DSP。项目包含量化、硬件、仿真、bitstream 及驱动芯片的聊天软件；截至 2026 年 12 月，模型已在仿真硬件中运行且芯片通过布局布线（250 MHz），尚未在真实板卡上运行，速度数据为估算。测试者可用现成包在 KR260/KV260 上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 完整链路：量化、Haskell/Clash 硬件、Verilator 仿真、Vivado 脚本与聊天软件
- 单次读权重可校验至多 4 个候选位置，平均每次通过产出 1.76 token
- 140 道数学题中 118 题正确（4-bit/INT8），与原 16-bit 模型的 120 题接近
- Haskell 工具通过 Docker 容器运行，宿主机只需 Docker 与 make

## 适用场景

- 在 KR260/KV260 板卡上本地运行带思考模式的小型语言模型
- 研究量化后整数运算模型在 FPGA 上的部署与验证
- 为需要本地离线语言模型的产品寻找无云端方案（作者征集合作方向）

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A language model that thinks before it answers, on a small FPGA board, with the hardware written in Haskell.**
> L5: This project turns Qwen3-1.7B, with thinking mode and an 8K context, into a chip design
> L118: The target is the **AMD Kria KR260** (`xck26-sfvc784-2LV-c`): 117,120 LUTs, 1,248 DSPs, 144 block RAMs, 64 UltraRA

## 星数曲线

```mermaid
xychart-beta
    title "chris-ch/openllm-clash 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-28 4 → 2027-01-01 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `727203ab1028` · [字段定义](../../DATASET.md)*
