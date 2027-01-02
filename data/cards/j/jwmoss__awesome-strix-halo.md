# jwmoss/awesome-strix-halo

⭐ 23 · CC0-1.0 · 推送 2026-12-31 · [GitHub](https://github.com/jwmoss/awesome-strix-halo) · [官网](https://jwmoss.github.io/awesome-strix-halo/) · 个人维护 · 中文 README

**AMD Strix Halo 平台的 LLM 推理引擎与工具资源清单**

面向 AMD Strix Halo（Ryzen AI Max+ 395, gfx1151）统一内存机器的精选清单：收录在该硬件上有实测数据的 LLM 推理引擎、环境配置指南、llama.cpp/vLLM/SGLang 分支与多机方案。收录门槛是条目自身 README 需点名 Strix Halo/Ryzen AI Max/gfx1151 或发布过该硬件上的实测结果，通用 ROCm 工具不在收录范围；条目附作者公开的证据，维护者自列项目遵循同一标准。提供英文与简体中文版本及可搜索站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 Official & Platform、Setup、Inference Engines、Forks、Multi-Machine 等类别组织条目
- 收录门槛：条目须点名 gfx1151 或附该硬件实测数据
- 覆盖 GPU（RDNA 3.5）、XDNA 2 NPU 与 128GB 统一内存相关资源
- 提供可搜索站点与双语版本

## 适用场景

- 为 Strix Halo 机器挑选有实测数据的本地推理引擎
- 查找该平台的 ROCm/NPU 环境配置指南
- 了解围绕这一芯片的社区引擎生态分布

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5: > A curated list of awesome LLM inference engines, tools, guides, and resources for AMD Strix Halo and its unified-m
> L13: Entries must name Strix Halo, Ryzen AI Max, Radeon 8050S/8060S, or `gfx1151` in their own README, or publish result
> L38: llama.cpp, Ollama, vLLM and SGLang all landed `gfx1151` paths upstream. The entries below are the Strix-specific fo

## 星数曲线

```mermaid
xychart-beta
    title "jwmoss/awesome-strix-halo 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 19 --> 24
    line [20, 23, 23]
```

2026-12-30 20 → 2027-01-02 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `6fe135fe5a0d` · [字段定义](../../DATASET.md)*
