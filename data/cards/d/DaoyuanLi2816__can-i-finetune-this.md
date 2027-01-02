# DaoyuanLi2816/can-i-finetune-this

⭐ 798 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/DaoyuanLi2816/can-i-finetune-this) · [官网](https://daoyuanli2816.github.io/can-i-finetune-this/) · 个人维护

**单卡 LLM 微调显存预估器：给出预算分解与可运行配方**

面向持有一张 NVIDIA GPU 的开发者，在加载权重前回答某模型能否在本地微调的问题。工具输出校准过的显存分量分解（权重、量化、梯度、优化器状态、激活、logits/loss）、降级建议与可运行的 LoRA/QLoRA 训练配方；核心估算不需 PyTorch 也不下载模型权重。估算校准基于 5 种 NVIDIA GPU（T4/RTX 4080/L4/A100-80GB/RTX PRO 6000 Blackwell）上 82 个实测案例，报告 MAPE 误差。通过 PyPI 安装，附带本地交互 demo。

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

- 显存分量分解与可行性判定，核心估算无需 PyTorch 与权重下载
- 基于 5 种 GPU 架构 82 个实测案例校准（含 6 个 OOM 边界）
- 生成可运行的 SFT/DPO/GRPO LoRA/QLoRA 配方并记录配置契约
- 识别 fused-3D MoE QLoRA 陷阱并推荐 BF16 LoRA 降级

## 适用场景

- 训练前判断我的显存能否跑下某个模型的 QLoRA
- 在 SFT/DPO/GRPO 间比较显存开销并得到降级建议
- 获取一份带配置记录的可运行微调配方

## 场景标签

`微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L21: `canifinetune` turns those questions into a calibrated memory breakdown,
> L22: degradation advice, and a runnable recipe. Core estimation needs **no PyTorch
> L67: logits/loss and overhead. Generated recipes use one Transformers/PEFT runtime,

## 星数曲线

```mermaid
xychart-beta
    title "DaoyuanLi2816/can-i-finetune-this 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 795 --> 799
    line [796, 797, 798, 798]
```

2026-12-04 796 → 2027-01-02 798（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f62b5401022e` · [字段定义](../../DATASET.md)*
