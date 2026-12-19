# duort-project/duort

⭐ 35 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/duort-project/duort) · [官网](https://doi.org/10.5281/zenodo.24944506) · 个人维护

**为双系统 VLA/WAM 策略提供实时低延迟推理的服务引擎**

面向机器人学的实时服务引擎：开箱支持 pi05、GR00T、LingBot-VLA2、SmolVLA 及自定义慢-快策略，通过免锁分页 KV 缓存、Split-K 交叉注意力、CUDA Graph 切片、FP8 量化与实时分块（RTC）降低延迟并提升并发机器人数。提供 OpenPI 兼容的 WebSocket 服务（duort serve）、GPU 基准 CLI（duort bench）与 PyTorch nn.Module 接口，支持多 GPU 与边云拆分部署。Linux、Python 3.10–3.12、NVIDIA SM80+。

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

- 开箱支持 pi05/GR00T/LingBot-VLA2/SmolVLA 等双系统策略
- duort serve 提供 OpenPI 兼容 WebSocket 服务，duort bench 提供 GPU 基准 CLI
- 免锁分页 KV/latent 缓存、C++ deadline batching、FP8 量化与 CUDA Graph 切片
- 支持多 GPU 流水线与边云拆分部署，SlowBackbone/FastHead 接口集成自定义模型

## 适用场景

- 在单张 GPU 上同时服务多台并发机器人的策略推理
- 以更低延迟部署 OpenPI 现有 pi05 检查点而无需重训
- 集成自定义双系统 VLA/WAM 并做多 GPU 或边云拆分
- 基准测试不同策略的延迟与并发表现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: **DuoRT** is a real-time serving engine for dual-system VLAs and WAMs—running `pi05`, `GR00T`, `LingBot-VLA2`, `Smo
> L45: - Drop-in OpenPI-compatible WebSocket server (`duort serve`) and GPU benchmark CLI (`duort bench`)
> L53: Install on Linux (`Python 3.10–3.12`, NVIDIA `SM80+`):

## 星数曲线

```mermaid
xychart-beta
    title "duort-project/duort 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 10 --> 38
    line [12, 19, 28, 31, 33, 35, 36, 34, 35, 35]
```

2026-12-03 12 → 2026-12-19 35（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `86bb9b236552` · [字段定义](../../DATASET.md)*
