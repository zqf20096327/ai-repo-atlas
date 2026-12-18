# sangharshadhyeta/Strata-HotRod

⭐ 116 · C++ · MIT · 推送 2026-12-17 · [GitHub](https://github.com/sangharshadhyeta/Strata-HotRod) · [官网](https://sangharshadhyeta.github.io/Strata-HotRod/) · 个人维护

**在 RTX 3060 + 30GB 内存上从 SSD 流式运行 125B MoE 模型的推理引擎**

Strata 的分支（MIT），面向愿意动手调优的本地部署爱好者：将 MoE 模型的专家权重分层放置在显卡、内存与 SSD 上并预读热专家，从而在 12 GB VRAM / 30 GB RAM 的消费级机器上运行 78-111 GB 的 Qwen3.8-Flash-Next（50-70 tok/s）与 Qwen4-35B-A3B（MTP 草稿下 140+ tok/s，262K 上下文）。CMake+CUDA 源码编译，Python 工具打包模型索引，通过 server.py 提供 HTTP 服务，数据不出本机。仅作者自己的 NVIDIA 卡测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 专家热/温/冷分层：显卡→内存→SSD，并预读即将路由的专家
- 同一引擎运行 Qwen3.8-Flash-Next 与 Qwen4-35B-A3B，架构从模型文件读取
- MTP 草稿、VRAM 专家缓存（命中率 92-95%）、int8 KV 缓存
- VRAM 安全线参数为其他程序保留显存（默认 512 MiB）

## 适用场景

- 在一张 RTX 3060 游戏卡上本地运行百亿级 MoE 大模型
- 内存有限的机器上以 SSD 换内存跑大模型
- 搭建本地推理服务，数据不离开本机

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L60: A fork of Strata by Niko1221 and contributors (MIT). Strata keeps the experts in
> L88: This engine (`strata`) runs Qwen3.8-Flash-Next and Qwen4-35B-A3B from the same code. Both are mixture-of-experts mo
> L156: Through the server (below) is the normal way. The engine itself reads `GEN` lines on stdin with `--serve`

## 星数曲线

```mermaid
xychart-beta
    title "sangharshadhyeta/Strata-HotRod 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 4 --> 126
    line [14, 38, 61, 68, 74, 83, 87, 91, 96, 97, 99, 100, 101, 103, 105, 106, 109, 111, 113, 114, 115, 116]
```

2026-11-19 14 → 2026-12-18 116（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `98560f18752b` · [字段定义](../../DATASET.md)*
