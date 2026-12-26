# DaoyuanLi2816/can-i-finetune-this

⭐ 797 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/DaoyuanLi2816/can-i-finetune-this) · [官网](https://daoyuanli2816.github.io/can-i-finetune-this/) · 个人维护 · 中文 README

**单卡 LLM 微调可行性预估工具：显存预算与可运行 LoRA 配方**

面向单张 NVIDIA GPU 用户，在加载模型权重前回答能否微调的问题：输入模型、方法（LoRA/QLoRA）、显存与序列长度，输出显存分解、配置建议与可运行配方，核心估算无需 PyTorch 与权重下载；另支持本地实测并与计划比对，附带 127.0.0.1 本地交互 demo。实测校准覆盖 RTX 4080/T4/L4/A100-80GB 四块 GPU，0.5B–14B 模型，报告 MAPE 与 OOM 边界；训练路径需符合条件的 Torch 轮子与额外依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 显存分量分解估算，核心路径无需 PyTorch 与权重下载
- 生成可运行的 LoRA/QLoRA 配方并保存 adapter 与重载检查
- 四块 NVIDIA GPU 实测校准（MAPE 6.37%，14.6–79.3 GiB）
- 本地 127.0.0.1:8765 交互式规划 demo

## 适用场景

- 微调前判断我的 16G 显卡能否跑下某个模型的 QLoRA
- 预算紧张时让工具推荐序列长度、batch size 与 LoRA rank
- 本地实跑训练并把观测结果与估算计划做比对

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L20: `canifinetune` turns those questions into a memory breakdown, configuration
> L57:  Model metadata, GPU memory and one shared configuration feed the estimator and recommender; installed recipes and 
> L111: |Core|`pip install canifinetune`|Python 3.10–3.14; estimate, recommend, recipes, reports and local demo|

## 星数曲线

```mermaid
xychart-beta
    title "DaoyuanLi2816/can-i-finetune-this 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-23", "2026-12-26"]
    y-axis "stars" 795 --> 798
    line [796, 797, 797]
```

2026-11-27 796 → 2026-12-26 797（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `23a15c6c1017` · [字段定义](../../DATASET.md)*
