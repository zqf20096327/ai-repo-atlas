# speai/local-llm-quantization-benchmark

⭐ 3 · 推送 2026-12-26 · [GitHub](https://github.com/speai/local-llm-quantization-benchmark) · [官网](http://quant.specul.com/) · 个人维护 · 中文 README

**本地量化 LLM 选型数据集：官方分×保真度估算分数**

该仓库维护一份量化模型选型数据与可视化站点：对 5 个旗舰模型的 67 个 GGUF 量化档位，用「官方原权重分数 × 量化保真度」公式给出估算分数，覆盖 24 项基准并按 4 类用例归一化合成，统一采用 Unsloth UD-Q2_K_XL 档位对比。数据来源逐条追溯到发布方 URL，附权利台账与 11 条差异说明；明确标注结果仅为方向性参考，缺失官方分数留空不补零。提供在线交互矩阵、基准专栏页、原始数据集与脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 67 个量化档位 × 24 项基准的估算分数矩阵
- 估算公式：官方分数 × 保真度 ÷ 100，跨协议数值不直接相减
- 来源台账逐条追溯发布方 URL，附权利与风险登记
- 提供原始数据集、Rights JSON 与脚本下载

## 适用场景

- 在固定显存/体积预算下挑选量化档位
- 查看某模型各基准的估算表现与数据出处
- 获取可复用的量化评测原始数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Find the highest-quality quantization at the same size · official original-weight score × quantization fidelity = 
> L93: - **Data sources & verification** — every official score and fidelity panel traced to its publisher URL; checked 20
> L95: - **Raw dataset** · Rights JSON · Scripts · Data licence · Code.

## 星数曲线

```mermaid
xychart-beta
    title "speai/local-llm-quantization-benchmark 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `8b626a3ab65d` · [字段定义](../../DATASET.md)*
