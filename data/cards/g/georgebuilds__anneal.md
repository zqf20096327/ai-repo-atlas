# georgebuilds/anneal

⭐ 36 · Go · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/georgebuilds/anneal) · [官网](https://georgebuilds.github.io/anneal/) · 个人维护

**给 Go 开发者的张量编译器：以图重写做自动微分并出 GPU 内核**

anneal 是 tinygrad 核心的从零 Go 移植：以 UOp 单一不可变 IR 表达前向、梯度与移动操作，自动微分作为图重写 pass 注入同一计算图，调度器跨前向/反向边界融合内核，编译到 WGSL 经 WebGPU 运行；后端零 CGO，纯 Go 导入 ONNX（约 100 个算子），CPU 纯 Go 解释器无需 GPU 即可运行。内置 CLI 与本地浏览器 studio（WASM 可视化 + SSE 执行）。定位为研究项目与学习工具，作者明确说明尚非生产框架的直接替代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 梯度作为图重写 pass 注入同一图，内核跨前向/反向边界融合
- 零 CGO WebGPU 后端 + 纯 Go ONNX 1.17 导入（约 100 算子）
- 同一编译器构建为 WASM，驱动浏览器内实时可视化
- 支持符号/动态形状与 JIT 捕获重放

## 适用场景

- 在 Go 项目中构建并训练小型神经网络
- 将 ONNX 模型导入 Go 环境经 WebGPU 推理
- 学习图重写 IR、rangeify 索引与内核融合机制
- 在浏览器中可视化编译图与生成的 WGSL 内核

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L15: anneal is a from-scratch Go port of tinygrad's modern, *rangeify-era* core. It takes tensor programs, lowers them t
> L23: - **It's a compiler, not an autodiff library.** Everything (forward ops, gradients, movement ops) is a single immut
> L143: |Backend|✅ WebGPU (native + WASM); CPU pure-Go interpreter (slice 2: movement ops, gather/scatter, non-contiguous 

## 星数曲线

```mermaid
xychart-beta
    title "georgebuilds/anneal 星数(近 4 点)"
    x-axis ["2026-11-11", "2026-11-16", "2026-11-21", "2026-12-10"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-11-11 34 → 2026-12-10 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b6ce2aebb1d8` · [字段定义](../../DATASET.md)*
