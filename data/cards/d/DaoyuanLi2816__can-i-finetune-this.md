# DaoyuanLi2816/can-i-finetune-this

⭐ 797 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/DaoyuanLi2816/can-i-finetune-this) · [官网](https://daoyuanli2816.github.io/can-i-finetune-this/) · 个人维护

**单卡 LLM 微调预检工具：估算显存预算并生成 LoRA/QLoRA 配方**

面向持有单张 NVIDIA GPU（消费级到 A100）想微调开源模型的用户，在加载权重前给出显存分项预算（权重、量化、梯度、优化器状态、激活、logits/loss）、配置建议与可运行配方；核心估算无需 PyTorch 与模型下载。提供本地 demo 页面与实测基准，覆盖四款 GPU 上 0.5B–14B 模型的 LoRA/QLoRA/全参训练。规划结果不保证训练能放下；Flash Attention 与 Liger 尚未合格。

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

- 显存分项估算，核心路径无需 PyTorch 与模型权重下载
- 生成可运行的 LoRA/QLoRA 配方并记录执行证据
- 四款 NVIDIA GPU 实测基准，报告 MAPE 与 OOM 边界
- 本地 demo 服务于 127.0.0.1:8765

## 适用场景

- 微调前估算单卡显存预算并选起始配置
- 预算紧张时按建议调整序列长度/批大小/LoRA rank
- 在本地实测训练并将结果作为证据贡献

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L20: `canifinetune` turns those questions into a memory breakdown, configuration
> L59: One configuration contract connects the plan to execution. The estimate accounts
> L109: |Core|`pip install canifinetune`|Python 3.10–3.14; estimate, recommend, recipes, reports and local demo|

## 星数曲线

```mermaid
xychart-beta
    title "DaoyuanLi2816/can-i-finetune-this 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-23", "2026-12-24"]
    y-axis "stars" 795 --> 798
    line [796, 797, 797]
```

2026-11-25 796 → 2026-12-24 797（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1bdb2f859928` · [字段定义](../../DATASET.md)*
