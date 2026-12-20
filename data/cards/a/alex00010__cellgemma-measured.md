# alex00010/cellgemma-measured

⭐ 5 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/alex00010/cellgemma-measured) · [官网](https://huggingface.co/spaces/alex000100/cellgemma-checks) · 个人维护

**对 google/cellgemma-e4b 的 37 项可复现实测声明与 17 项撤回记录**

针对 google/cellgemma-e4b 的第三方测量工程：将 37 项声明各配一个无需 GPU、数分钟内可运行的检查脚本，附结论、阳性对照与限制；同时记录作者自己 17 项被推翻的结论及原因（如 prompt 未按模型卡要求封装）。提供预注册机制（SHA-256 封存数据、不匹配即中止）、预检脚本 preflight.py 可作为基因是否落在模型窗口内的门控。明确声明本仓库不是模型、也不是对 CellGemma 的改进。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 37 项声明每项配可独立运行的检查脚本，均无需 GPU
- 17 项自撤回结论带日期与推翻它的对照
- 预注册封存：SHA-256 化合物清单校验，不匹配脚本中止
- preflight.py 以退出码作门控，判断基因是否在模型 1,000 高表达窗口内

## 适用场景

- 在将 CellGemma 用于实际任务前，用脚本核验它对『我的基因、我的细胞系』是否有效
- 复现或质疑该模型已发表的基准结果
- 学习如何在没有 GPU 的情况下对生物学模型做带对照的测量

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Preprint describing this work: *Measuring the setup, not the score: prompt format, rank-dominated magnitudes and eva
> L72: **What this is not:** not a model, not an improvement on CellGemma, and not a verdict on whether
> L85: 1. **Every claim, a script.** If it cannot be run, it does not go in.

## 星数曲线

```mermaid
xychart-beta
    title "alex00010/cellgemma-measured 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-16", "2026-12-20"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-10 3 → 2026-12-20 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `fa90b31c4fac` · [字段定义](../../DATASET.md)*
