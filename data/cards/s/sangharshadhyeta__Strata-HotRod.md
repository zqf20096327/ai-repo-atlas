# sangharshadhyeta/Strata-HotRod

⭐ 116 · C++ · MIT · 推送 2026-12-18 · [GitHub](https://github.com/sangharshadhyeta/Strata-HotRod) · [官网](https://sangharshadhyeta.github.io/Strata-HotRod/) · 个人维护

**在 12GB 显卡和低内存 PC 上以 SSD 分层加载运行大 MoE 模型的推理引擎**

Strata 的分支（MIT 许可），是一个本地推理引擎：将 MoE 模型的专家权重分层放置在 VRAM、RAM 与 SSD 上，并预判读取专家，从而在单张 RTX 3060（12GB）与约 30GB 内存的 PC 上运行 78-111GB 的 GGUF 量化模型，README 报告 15-140+ tokens/s、最高 262K 上下文。通过 cmake 从源码编译构建，依赖 CUDA 与 GGUF 模型文件，经 stdin 引擎或附带 Python 服务器对外提供生成服务。仅作者自己的 NVIDIA 硬件经过测试，面向愿意自行调优的本地部署用户。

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

- 专家分层：VRAM 热、RAM 温、SSD 冷，支持 111GB 模型跑在 30GB 内存 PC
- MTP 草稿与预读机制，README 报告 Qwen4-35B-A3B 140+ tokens/s、262K 上下文
- 附带 serve/server.py 以配置文件启动引擎并提供 HTTP 服务
- 支持 int8 KV 缓存与 VRAM 安全余量设置

## 适用场景

- 在没有云服务和高端显卡的家用 PC 上本地运行大型 MoE 模型
- 为本地 LLM 服务搭一个可调参的推理后端
- 研究 MoE 专家卸载与 SSD 分层加载的实现方式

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
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 31 --> 123
    line [38, 61, 68, 74, 83, 87, 91, 96, 97, 99, 100, 101, 103, 105, 106, 109, 111, 113, 114, 115, 116, 116]
```

2026-11-20 38 → 2026-12-19 116（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `84215b172a35` · [字段定义](../../DATASET.md)*
