# zakuro-ai/sakura

⭐ 17 · Python · BSD-3-Clause · 推送 2026-12-22 · [GitHub](https://github.com/zakuro-ai/sakura) · [官网](https://docs.zakuro-ai.com/sakura/overview) · 组织维护

**为 PyTorch 训练循环提供不改动代码的加速服务库**

Sakura 以适配器形式接入 PyTorch DDP、Lightning 和 Hugging Face Trainer，用户逐行开启训练服务：评估与 checkpointing 移出训练线程异步执行、混合精度、torch.compile 与 ZeRO-1 优化器分片，模型、数据和训练循环保持不变。提供单文件 demo.py 无需 GPU 与数据下载即可对比计时，另可把任务分发到独立的 sakura-worker 进程。以 sakura-ml 包发布，提供 macOS/Linux/Windows 的 wheel，Python 3.10+，采用 BSD-3-Clause 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 异步评估与 checkpointing：评估与下一 epoch 重叠执行
- 接入 DDP/Lightning/HF Trainer 的三种适配器
- ZeRO-1 优化器分片、混合精度与 torch.compile 支持
- 单文件 demo，CPU 即可运行，无构建步骤

## 适用场景

- 不重写训练循环地为现有 PyTorch 训练提速
- 评估和保存 checkpoint 不阻塞训练线程
- 单机或分布式训练中启用 ZeRO-1 与混合精度

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L15: Sakura plugs into PyTorch DDP, Lightning and the Hugging Face Trainer, and adds training services you switch on one
> L40: pip install sakura-ml                              # wheels for macOS, Linux and Windows, Python 3.10+

## 星数曲线

```mermaid
xychart-beta
    title "zakuro-ai/sakura 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-10", "2026-12-28"]
    y-axis "stars" 16 --> 19
    line [18, 17, 17]
```

2026-11-29 18 → 2026-12-28 17（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `39608a44b625` · [字段定义](../../DATASET.md)*
