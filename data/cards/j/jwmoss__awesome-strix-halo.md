# jwmoss/awesome-strix-halo

⭐ 25 · CC0-1.0 · 推送 2026-12-31 · [GitHub](https://github.com/jwmoss/awesome-strix-halo) · [官网](https://jwmoss.github.io/awesome-strix-halo/) · 个人维护 · 中文 README

**面向 AMD Strix Halo 平台的 LLM 推理引擎与资源清单**

针对 AMD Strix Halo（Ryzen AI Max+ 395，gfx1151）统一内存 APU 的精选清单，收录 LLM 推理引擎、配置指南与工具。条目按官方平台组件、环境配置、专用引擎、llama.cpp 分支、vLLM/SGLang 插件、跨平台引擎及多机混合部署分类组织；收录门槛要求条目自身 README 标明 Strix Halo 相关标识或在该硬件上发布实测数据。提供中英双语版本与可搜索站点，维护者声明自行收录的项目遵循同一标准。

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

- 收录门槛：条目须标明 gfx1151/Ryzen AI Max 或发布实测数据
- 按引擎类型分类：专用引擎、llama.cpp 分支、vLLM/SGLang 插件
- 覆盖 GPU（RDNA 3.5 iGPU）与 NPU（XDNA 2）双后端条目
- 提供中英双语版本与可搜索站点

## 适用场景

- 为 Strix Halo 机器挑选本地 LLM 推理引擎
- 查找 128GB 统一内存配置的安装与调优指南
- 对比社区在该硬件上发布的实测推理数据

## 场景标签

`精选清单` `推理引擎` · 领域:学习与行业

## 证据(README 行号)

> L5: > A curated list of awesome LLM inference engines, tools, guides, and resources for AMD Strix Halo and its unified-m
> L13: Entries must name Strix Halo, Ryzen AI Max, Radeon 8050S/8060S, or `gfx1151` in their own README, or publish result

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `64d7ed59b0d5` · [字段定义](../../DATASET.md)*
