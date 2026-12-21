# lifeidle/muse-glimmer-1.5-30b-benchmarks

⭐ 33 · HTML · 推送 2026-12-20 · [GitHub](https://github.com/lifeidle/muse-glimmer-1.5-30b-benchmarks) · [官网](https://models.specul.com/benchmark/matrix4d.html) · 个人维护 · 中文 README

**Muse Glimmer 1.5 30B 本地部署实测数据集：按显存/量化/引擎选型**

收录 Muse Glimmer 1.5 30B 模型的公开实测数据（50 条），按「量化档 × 硬件显存档 × 推理引擎」三维交叉组织，覆盖 llama.cpp / vLLM / MLX / muse-inference / SGLang 等引擎在 RTX 5090、2×3090、Apple M5 等平台的解码速度与质量数据，含 Unsloth 逐档量化保真度表与交互式选型图表。面向想在 24GB 级本地硬件上部署该模型的用户；数据带来源署名，接受社区 Issue/PR 补充实测，仓库本身是数据与图表集合，不含可运行程序。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50 条实测按显存档位 × 引擎族 × 量化族三维交叉索引
- Unsloth UD v3.1 13 档量化保真度表与 QAT 精确转换分析
- 提供在线四维选型矩阵与离线交互图表
- 社区实测开放收录，数据逐条标注来源

## 适用场景

- 24GB 显卡上为该模型选量化档和上下文方案
- 对比 llama.cpp / vLLM / MLX / muse-inference 在同一模型上的实测表现
- 按显存档位查找可复现的启动参数与 KV 量化配置

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # Muse Glimmer 1.5 30B 实测矩阵：量化 × 硬件 × 引擎
> L31: > 本仓记录 Muse Glimmer 1.5 的「量化 × 硬件 × 引擎」公开实测，方法与姊妹仓 `lifeidle/qwen4-35b-a3b-benchmarks`、`lifeidle/mistral-5-nano-nem
> L125: > 本仓库收集公开来源的实测：量化档位、硬件、引擎三维交叉下的速度与质量。完整数据与来源见 BENCHMARKS.md。

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/muse-glimmer-1.5-30b-benchmarks 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-12-20 33 → 2026-12-21 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `a7ee12792973` · [字段定义](../../DATASET.md)*
