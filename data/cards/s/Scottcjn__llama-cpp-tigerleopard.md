# Scottcjn/llama-cpp-tigerleopard

⭐ 68 · C++ · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/Scottcjn/llama-cpp-tigerleopard) · [官网](https://rustchain.org) · 个人维护

**让 PowerPC 老款 Mac（Tiger/Leopard）本地运行 llama.cpp 推理**

将 llama.cpp 移植到 Mac OS X Tiger 10.4 与 Leopard 10.5、PowerPC G4/G5 处理器上，提供 CPU 纯推理路径与 AltiVec SIMD 加速，无需 GPU。README 给出在老系统上从源码构建的完整流程：需自建 CMake 3.14+（Xcode 2.5/3.1、GCC 4.0/4.2），并附构建参数、按内存分级的量化模型建议（TinyLlama/Phi-2 等 Q4_0）与已知问题（HDD 加载慢、G4 超 2 线程无收益）。性能数据为作者单机自测，仓库声明尚无独立复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama.cpp 在 PPC G4/G5 上的可用移植，纯 CPU 推理并启用 AltiVec SIMD
- 提供老系统上从源码构建 CMake 3.14+ 的完整指引及构建参数
- 按 1-8GB 内存分级的 Q4_0 量化模型推荐表
- 明确声明性能数据未经独立复现并列出复现缺口

## 适用场景

- 在 2005 年前后的 Power Mac/PowerBook 上跑小型 LLM
- 复古计算爱好者复现老硬件推理实验
- 作为 Sophiacord 分布式系统中的 vintage 节点参与推理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L4: **LLM inference on classic Mac OS X (Tiger and Leopard) on PowerPC.**
> L6: This is a working port of llama.cpp for Mac OS X Tiger (10.4) and Leopard (10.5) running on PowerPC G4 and G5 proces
> L12: - **No GPU required** - pure CPU inference

## 星数曲线

```mermaid
xychart-beta
    title "Scottcjn/llama-cpp-tigerleopard 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-18", "2026-11-28", "2026-12-06", "2026-12-08"]
    y-axis "stars" 66 --> 71
    line [70, 68, 67, 68, 68]
```

2026-11-08 70 → 2026-12-08 68（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `36a72d3ba2f7` · [字段定义](../../DATASET.md)*
