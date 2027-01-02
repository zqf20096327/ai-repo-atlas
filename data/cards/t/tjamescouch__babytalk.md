# tjamescouch/babytalk

⭐ 3 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/tjamescouch/babytalk) · [官网](https://tjamescouch.github.io/babytalk/) · 个人维护

**教育向字符级 transformer 语言模型，整型定义为可读的选择演算**

以 sel（selection calculus）语言书写的字符级语言模型仓库：模型定义即一个 argmin 目标，attention 与 causal mask 均为几行索引式定义，无框架、无训练循环、无 Python 训练代码。提供三级模型阶梯（mumble/parrot/talk）在 TinyStories 语料上对比 held-out 损失，CI 每次推送从零重训并校验排序。可通过 pip 安装 selection-calculus 运行，可编译为独立 JAX 代码，另有 WebGPU 浏览器端训练工作台与 FPGA（Lattice ECP5/iCESugar-Pro）上的 Verilog 实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型定义以 sel 语言写成，attention 与 causal mask 为可读的索引式定义
- 三级模型阶梯对比 held-out 损失，CI 自动重训并校验排序
- 浏览器端 WebGPU 训练工作台，含 CPU Float32Array 回退
- 34,112 权重的 Q5.11 Verilog 实现在 iCESugar-Pro FPGA 上运行

## 适用场景

- 逐行阅读字符级 transformer 的定义与训练目标
- 在浏览器中训练或调参小型字符级语言模型
- 在 FPGA 硬件上运行完整的 transformer 推理

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: A character-level language model whose entire definition is an argmin
> L17: talk = @ E[(x, y) ~ Dtr] +[i] xent(net(x)[i], y[i]) / L
> L98: sel run src/corpus.sel src/models/*.sel src/ladder.sel --show-all

## 星数曲线

```mermaid
xychart-beta
    title "tjamescouch/babytalk 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a7d781337e81` · [字段定义](../../DATASET.md)*
