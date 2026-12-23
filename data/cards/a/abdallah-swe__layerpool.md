# abdallah-swe/layerpool

⭐ 24 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/abdallah-swe/layerpool) · [官网](https://pypi.org/project/layerpool/) · 个人维护

**把多台设备的内存池化，按层切分来训练大模型**

layerpool 将单个模型按层切分到多台机器上联合训练：本机保留嵌入与输出头并运行训练代码，各设备按内存与实测速度持有连续层块，激活前向、梯度回传。支持 NVIDIA/AMD GPU、Apple Silicon（MLX 或 PyTorch）与 CPU 混合组网，设备断开后其余设备接管其层并从检查点恢复。兼容 transformers Trainer 与 TRL（SFT/DPO/KTO），支持 LoRA、QLoRA、全量微调、从零训练与强化学习，可经 cloudflared 隧道跨互联网组网，并提供实时仪表盘。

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

- 模型按层切分跨设备训练，设备断开后其余设备从检查点接管其层
- 兼容 transformers Trainer 与 TRL 的 SFT/DPO/KTO 训练器
- 支持 NVIDIA GPU、Apple Silicon（MLX/PyTorch）与 CPU 混合使用
- 提供实时仪表盘与自动负载分层（按内存与实测速度分配）

## 适用场景

- 用家里多台电脑联合微调超出单机显存的模型
- 在笔记本、台式机与云端 GPU 上分摊 LoRA/QLoRA 训练
- 把 Colab/Kaggle 的免费 GPU 加入本地训练池

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L7: One model, split by layers across all your machines. Their memory is pooled, and they train it as one.
> L52: - **Every kind of training.** LoRA, QLoRA, full fine-tuning, training from scratch, DPO, KTO and other preference m
> L60: pip install layerpool

## 星数曲线

```mermaid
xychart-beta
    title "abdallah-swe/layerpool 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-06", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1 --> 26
    line [3, 9, 14, 15, 17, 19, 21, 22, 23, 24, 24]
```

2026-11-24 3 → 2026-12-23 24（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0f554e1c6d58` · [字段定义](../../DATASET.md)*
