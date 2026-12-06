# lifeidle/Qwen4-35B-A3B-5090-Laptop-24GB

⭐ 8 · Python · 推送 2026-12-04 · [GitHub](https://github.com/lifeidle/Qwen4-35B-A3B-5090-Laptop-24GB) · 个人维护 · 中文 README

**RTX 5090 笔记本 24GB 上本地部署 Qwen4-35B 的实测与启动脚本**

围绕 Qwen4-35B-A3B UD-IQ4_XS GGUF 在 RTX 5090 Laptop 24GB 上的本地部署与基准测试记录：使用 llama.cpp b12973 CUDA nightly 引擎，把 20B engram/PLE 查表留在内存、权重进显存（实测 20.96GiB），给出 prefill 3.4–4.0k tok/s、decode 最高 157 tok/s 等实测数据，含 MTP 推测解码、并发、量化精度对比图表（中英双语）与原始数据；提供一键启动 .bat 脚本与 python 基准脚本供复现，并通过 llama-server 暴露 OpenAI 兼容 API。适合需要在 24GB 显存硬件上本地运行该模型的用户参考。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实测数据：prefill 3,391–4,033 tok/s，decode 最高 157.3 tok/s
- engram/PLE 查表 offload 到内存的 24GB 显存适配方案
- MTP 推测解码带来 +22.5% 提升，1/2/4 并发吞吐数据
- 一键启动脚本与 python 基准脚本可复现全部测量

## 适用场景

- 在 24GB 显存笔记本 GPU 上本地部署 Qwen4-35B-A3B GGUF
- 对比不同量化档位（UD-IQ4_XS 等）的显存占用与精度
- 复现或参考本地 LLM 基准测试方法与原始数据

## 场景标签

`模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L66: **中文**：24GB 笔记本 5090 上跑 Qwen4 的关键不是把 30GB 全塞进显存，而是把 20B 的 engram/PLE 查表留在内存。选 UD-IQ4_XS 是因为它是官方推荐的 24GB 量化档：权重约 20.
> L78: - 一键启动脚本 · 测试脚本 · 原始数据
> L95: 双击 `scripts/start-qwen4-24g.bat`，打开 `http://127.0.0.1:8082`，或运行 `python benchmarks/run_bench.py` 重新测试。

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/Qwen4-35B-A3B-5090-Laptop-24GB 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 5 --> 9
    line [6, 8]
```

2026-12-05 6 → 2026-12-06 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `bcd7f9c49ff9` · [字段定义](../../DATASET.md)*
