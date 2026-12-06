# NandhaKishorM/sthiti

⭐ 150 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/NandhaKishorM/sthiti) · [官网](https://sthiti.embedding.in) · 个人维护

**不改权重、在使���中持续学习的模型训练方法**

Sthiti 是一个以代码与实验记录形式发布的训练方法项目：在不修改任何权重的前提下训练冻结模型，通过闭式线性探针读取隐状态并生成可检验、可删除的 lesson；另有 Imprint 组件以三次前向传播存储新事实。附带逐轮实验记录、未成功尝试的记录与复现脚本。面向机器学习与 AI 安全研究者，运行需 torch/transformers，主实验需一块 B200 GPU，测试可无 GPU 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 不改权重的持续学习：lesson 写入前向计算，可逐条保留、测试或移除
- 每条 lesson 须在 2,400 道未见题上满足 fixed − broken ≥ 2·√(fixed + broken) 才被保留
- Imprint 组件以三次前向传播存储新事实，支持逐事实删除
- 含 Imprint 与 LoRA 的对比实验数据及未成功方法的记录

## 适用场景

- 复现冻结模型在不改权重下持续学习的实验
- 在科研中比较 lesson、Imprint 与 LoRA/微调的效果
- 研究带逐项检验的模型自更新安全机制

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16: **In short.** Sthiti is a training method beyond fine-tuning: it trains a frozen model without changing a single
> L164:  pip install -e . # numpy, torch, transformers, datasets
> L166:  python -m sthiti.run # the run behind the table above: one B200, about 45 minutes

## 星数曲线

```mermaid
xychart-beta
    title "NandhaKishorM/sthiti 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 37 --> 160
    line [47, 112, 130, 150]
```

2026-12-03 47 → 2026-12-06 150（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `42610c35caf5` · [字段定义](../../DATASET.md)*
