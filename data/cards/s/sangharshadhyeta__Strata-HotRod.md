# sangharshadhyeta/Strata-HotRod

⭐ 118 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/sangharshadhyeta/Strata-HotRod) · [官网](https://sangharshadhyeta.github.io/Strata-HotRod/) · 个人维护

**让 12GB 显卡 + 30GB 内存本地运行 125B MoE 大模型的推理引擎**

Strata 的 fork，一个本地 MoE 模型推理引擎：将专家权重分层放置在 VRAM、RAM 与 SSD 三级存储上并预读取专家，使 RTX 3060 12GB、31GB RAM 的 PC 能以 50-70 tok/s 运行 78-111GB 的 Qwen3.8-Flash-Next，以 140+ tok/s（MTP draft）运行 Qwen4-35B-A3B，支持 262K 上下文。CMake+CUDA 源码构建，配套 Python 打包工具生成模型索引与草稿目录，通过内置 server 提供服务。作者声明仅在 NVIDIA 卡上测试、仅周末维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家权重 VRAM/RAM/SSD 三级分层与预读取，30GB RAM 承载 111GB 模型
- MTP 草稿头与查找草稿两条投机解码路径（140+ 与 71-76 tok/s）
- 同一引擎从模型文件读取架构，支持 Qwen3.8-Flash-Next 与 Qwen4-35B-A3B
- ds-v41 分支另支持 DeepSeek-V4.1-Flash 及其 Coder 版

## 适用场景

- 在没有数据中心硬件的家用游戏 PC 上本地运行百亿/千亿级 MoE 模型
- 低内存环境下做长上下文（131K-262K）本地推理
- 自行调参、分叉并针对自己的硬件改造推理引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L49:  A 125-billion-parameter AI (Qwen3.8-Flash-Next) on one gaming card, streaming from your SSD.
> L85: A fork of Strata by Niko1221 and contributors (MIT). Strata keeps the experts in
> L113: This engine (`strata`) runs Qwen3.8-Flash-Next and Qwen4-35B-A3B from the same code. Both are mixture-of-experts m
> L152: cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DSTRATA_ENABLE_CUDA=ON -DSTRATA_BUILD_TESTS=OFF \

## 星数曲线

```mermaid
xychart-beta
    title "sangharshadhyeta/Strata-HotRod 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 99 --> 119
    line [100, 101, 103, 105, 106, 109, 111, 113, 114, 115, 116, 117, 116, 118, 118]
```

2026-12-03 100 → 2027-01-01 118（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `9b32ecf0eb1e` · [字段定义](../../DATASET.md)*
