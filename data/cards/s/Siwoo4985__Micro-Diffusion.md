# Siwoo4985/Micro-Diffusion

⭐ 38 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Siwoo4985/Micro-Diffusion) · 个人维护

**学习用：~150 行纯 Python 实现文本扩散模型**

受 Karpathy MicroGPT 启发的教学项目，在姓名数据集上训练字符级离散扩散模型：训练时按随机时间步对位置加噪掩码，生成时从全掩码序列出发，按置信度逐位填充。提供三个脚本（两层 MLP、带跳连的三层 MLP、四层双向 Transformer）供对比，含采样温度扫描与掩码消失可视化选项。用 NumPy 即可运行前两个脚本，Transformer 需 PyTorch。脚本不保存检查点、不测留出集准确率，定位为学习用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ~150 行纯 Python 实现文本扩散的训练与采样
- 三个规模递进的模型脚本可对比（MLP/带跳连 MLP/Transformer）
- 采样温度扫描与掩码逐步消失过程的可视化
- 附 unittest 测试掩码调度

## 适用场景

- 学习离散扩散模型（D3PM/MDLM）的核心机制
- 在姓名生成等小任务上亲手跑通加噪-去噪流程
- 对比不同模型结构下的扩散采样效果

## 场景标签

 · 领域:AI 学习/模型实现

## 证据(README 行号)

> L9: Micro Diffusion trains a character model on first names. Give it `e__a` and it
> L55: |train_minimal.py|Two-layer MLP|12|5,000|

## 星数曲线

```mermaid
xychart-beta
    title "Siwoo4985/Micro-Diffusion 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-29", "2026-12-03", "2026-12-22"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-11-23 36 → 2026-12-22 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `deeb5ab1db24` · [字段定义](../../DATASET.md)*
