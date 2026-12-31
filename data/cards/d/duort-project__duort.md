# duort-project/duort

⭐ 39 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/duort-project/duort) · [官网](https://doi.org/10.5281/zenodo.24944506) · 个人维护

**机器人双系统 VLA/WAM 的实时推理服务引擎**

面向机器人领域的实时推理服务引擎：以 Slow/Fast 双流架构服务双系统 VLA 与世界动作模型，原生加载 Hugging Face 与 OpenPI JAX/Orbax 检查点，内置免锁分页 KV 与潜变量缓存、C++ deadline batching、CUDA Graph 切片与 FP8 量化等机制以降低延迟并提升并发。提供 WebSocket 策略服务器（duort serve）、GPU 基准 CLI（duort bench）及 Python 库接口，用户可通过子类化 SlowBackbone/FastHead 接入自定义策略；支持多 GPU 分解部署与边云拆分。运行需 Linux、NVIDIA SM80+ GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 开箱支持 pi05、GR00T、SmolVLA、X-VLA 等九款双系统策略
- drop-in OpenPI 兼容 WebSocket 服务器与 GPU 基准 CLI
- 分页 KV/潜变量缓存、deadline batching、CUDA Graph 切片、FP8 量化
- 预编译 CUDA 12.8 wheel 免编译安装，亦支持 nvcc 源码编译

## 适用场景

- 在单块 GPU 上以低延迟服务多个并发机器人的 VLA 策略
- 将自定义双系统 VLA/WAM 集成为低延迟推理服务
- 对机器人策略服务做 GPU 性能基准测试
- 以边云拆分或多 GPU 流水线方式部署大规模 Slow 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Fast serving engine for dual-system VLAs and WAMs
> L14: **DuoRT** is a real-time serving engine for dual-system VLAs and WAMs—running `pi05`, `GR00T`, `LingBot-VLA2`, `Smo
> L45: - Drop-in OpenPI-compatible WebSocket server (`duort serve`) and GPU benchmark CLI (`duort bench`)

## 星数曲线

```mermaid
xychart-beta
    title "duort-project/duort 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 10 --> 41
    line [12, 19, 28, 31, 33, 35, 36, 34, 35, 36, 37, 38, 39, 39]
```

2026-12-03 12 → 2026-12-31 39（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d1b3feeb2e7b` · [字段定义](../../DATASET.md)*
