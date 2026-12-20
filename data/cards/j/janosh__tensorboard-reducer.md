# janosh/tensorboard-reducer

⭐ 78 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/janosh/tensorboard-reducer) · [官网](https://pypi.org/project/tensorboard-reducer) · 个人维护

**为研究者合并多条 TensorBoard 训练曲线并计算统计量**

读取 PyTorch SummaryWriter、TensorFlow 等工具写入的 TensorBoard event 文件，对多次运行（如模型集成训练）的标量指标逐步计算 mean/std/min/max/median 等 pandas DataFrame 归约，输出为新的 TensorBoard runs 或 CSV/JSON/Excel 文件。提供 CLI（tb-reducer）与 Python API 两种用法，不要求安装 PyTorch 或 TensorFlow；提供 --lax-tags/--lax-steps 等标志处理标签集或步数不一致的情况，Excel 支持需额外安装依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对多条 run 的每个标量做逐步统计归约（支持任意 pandas 归约方法）
- 输出为 TensorBoard runs 或 CSV/JSON/Excel，支持 .gz/.bz2 压缩
- 读取 event 文件无需安装 PyTorch 或 TensorFlow
- 提供 CLI 与 Python API，附 Binder/Colab 示例 notebook

## 适用场景

- 训练模型集成时平均 loss/accuracy 曲线以降低噪声
- 比较不同模型或训练方法时建立性能差异的统计显著性
- 把多次实验指标导出为 CSV/JSON 供后续分析

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L9: Combine several TensorBoard runs into one: compute per-step statistics (`mean`, `std`, `min`, `max`, `median` or any
> L11: It reads event files written by PyTorch's `SummaryWriter`, TensorFlow or anything else that logs TensorBoard scalar

## 星数曲线

```mermaid
xychart-beta
    title "janosh/tensorboard-reducer 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 77 --> 79
    line [78, 78]
```

2026-11-21 78 → 2026-12-20 78（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b84857ac0e40` · [字段定义](../../DATASET.md)*
