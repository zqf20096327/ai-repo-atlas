# georgebuilds/anneal

⭐ 38 · Go · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/georgebuilds/anneal) · [官网](https://georgebuilds.github.io/anneal/) · 个人维护

**Go 语言张量编译器：tinygrad 的从零移植**

将 tinygrad 的 rangeify-era 核心从零移植为 Go 实现：所有前向算子、梯度与 movement 算子统一为不可变 UOp IR，通过图重写进行调度与内核融合，反向传播作为图重写 pass 实现，跨前向/反向边界融合内核。后端为 WebGPU（原生+WASM），附带纯 Go CPU 解释器；支持零 CGO 导入 ONNX 1.17，`anneal web` 提供本地浏览器 studio（8 个视图，零遥测，模型字节不出本机）。示例覆盖 MLP、nanoGPT、Llama 风格解码器、ViT、DiT、GPT-2 微调等，定位为研究项目与学习载体，README 声明尚非生产框架的直接替代品。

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

- autodiff 作为图重写 pass，内核跨前向/反向边界融合
- WebGPU（原生+WASM）与纯 Go CPU 解释器双后端，无 GPU 也可运行 CPU 路径
- 零 CGO 导入 ONNX 1.17（约 100 算子），带位精确校验门
- `anneal web` 本地浏览器 studio，编译视图在 WASM 中运行

## 适用场景

- 在 Go 项目中构建并训练小型神经网络
- 将 ONNX 模型导入并在 WebGPU 上推理
- 学习图重写编译器与 rangeify autodiff 的实现
- 在浏览器中可视化编译过程与生成的 WGSL 内核

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: **A tensor compiler in Go. Autodiff is a graph rewrite, kernels fuse across the forward/backward seam, ONNX import i
> L15: anneal is a from-scratch Go port of tinygrad's modern, *rangeify-era* core. It takes tensor programs, lowers them t
> L23: - **It's a compiler, not an autodiff library.** Everything (forward ops, gradients, movement ops) is a single immut

## 星数曲线

```mermaid
xychart-beta
    title "georgebuilds/anneal 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-12-03 36 → 2027-01-02 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d12815b15a9a` · [字段定义](../../DATASET.md)*
