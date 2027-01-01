# georgebuilds/anneal

⭐ 38 · Go · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/georgebuilds/anneal) · [官网](https://georgebuilds.github.io/anneal/) · 个人维护

**Go 语言的张量编译器，tinygrad 从零移植版**

用 Go 从零实现的张量编译器，移植 tinygrad 的 rangeify 核心：前向、梯度与 movement ops 统一为不可变 UOp IR，autodiff 作为图重写 pass 注入同一张图，调度器跨前向/反向边界融合 kernel，经 WebGPU 生成 WGSL。支持 ONNX 1.17 零 CGO 导入（约 100 个算子，含位精确测试门与 234 例一致性语料）。附 `anneal web` 本地浏览器 studio（8 个视图，WASM 编译 + SSE 原生执行，零遥测）。定位为研究项目与学习工具，作者声明尚非生产框架的即插替代品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- autodiff 实现为图重写 pass，kernel 跨前向/反向边界融合
- 零 CGO 的 ONNX 导入，带位精确与 onnxruntime golden 双重校验
- `anneal web` 本地浏览器 studio，模型字节不出本机
- 纯 Go CPU 解释器后端，无 GPU 也可运行

## 适用场景

- 学习图重写编译器与 rangeify autodiff 的实现机制
- 在浏览器中可视化与回放编译 trace、kernel 融合过程
- 在 Go 项目中以库形式构建并训练小型神经网络
- 导入 ONNX 模型并编译为 WebGPU kernel 执行

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **A tensor compiler in Go. Autodiff is a graph rewrite, kernels fuse across the forward/backward seam, ONNX import i
> L15: anneal is a from-scratch Go port of tinygrad's modern, *rangeify-era* core. It takes tensor programs, lowers them t

## 星数曲线

```mermaid
xychart-beta
    title "georgebuilds/anneal 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-12-02 36 → 2027-01-01 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `65320f5fd5cc` · [字段定义](../../DATASET.md)*
