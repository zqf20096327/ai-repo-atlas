# Omthoughts/budget-think

⭐ 3 · Jupyter Notebook · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Omthoughts/budget-think) · 个人维护

**推理 LLM 熵值自适应早出的训练无关解码策略库**

提供名为 Diminishing Criterion Model（DCM）的 PyTorch LogitsProcessor：按时间线性放宽的熵阈值监测 8-token 滚动 Shannon 熵，满足连续步数条件后注入 </think> 使模型提前给出最终答案，无需额外训练。README 记录了包含两个负结果的完整研究过程（嵌入层缩放、logit 抑制），并附 GSM8K-50/MATH-50 上的对比计分板、McNemar 统计复算脚本与 Python API 示例。以 git clone + pip install -e 方式安装，MIT 许可。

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

- 训练无关的熵阈值线性放宽调度 τ(t) 实现推理早退
- 以 transformers LogitsProcessor 形式接入现有模型推理
- 附结果 CSV 与 scripts/compute_stats.py 复算配对 McNemar p 值
- 文档化两个负结果（RMSNorm 尺度不变性、logit 抑制失效）的推导与验证脚本

## 适用场景

- 在有限 max_new_tokens 预算下运行小型推理模型
- 复现/核对 GSM8K 与 MATH 上的早退策略计分板
- 在自己的推理模型上尝试熵基早退解码调度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: > **Training-free, bio-inspired adaptive entropy early-exit that eliminates compulsive overthinking in reasoning LLM
> L119: from transformers import LogitsProcessorList
> L131: …（29 行代码略）

## 星数曲线

```mermaid
xychart-beta
    title "Omthoughts/budget-think 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `4583f338b53d` · [字段定义](../../DATASET.md)*
