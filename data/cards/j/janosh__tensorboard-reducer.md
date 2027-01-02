# janosh/tensorboard-reducer

⭐ 77 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/janosh/tensorboard-reducer) · [官网](https://pypi.org/project/tensorboard-reducer) · 个人维护

**聚合多个 TensorBoard 运行并计算统计量的工具**

读取 PyTorch SummaryWriter、TensorFlow 等写入的 TensorBoard event 文件，对每次训练运行的标量指标按步计算 mean/std/min/max 等 pandas 缩减统计量，用于模型集成训练时降低曲线噪声、评估性能差异的统计显著性。结果可写回新的 TensorBoard 运行或 CSV/JSON/Excel 文件。提供 CLI（tb-reducer）与 Python API，支持 --lax-steps、--interpolate-steps、--lax-tags 等处理不同步数/标签集的选项，Excel 输出需安装额外依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 PyTorch/TensorFlow 等产生的 event 文件，无需安装对应框架
- 支持 14 种 pandas 缩减操作（mean/median/std/var/sem/min/max 等）
- 输出为新的 TensorBoard 运行或 CSV/JSON/Excel 文件
- 支持不同步数/标签集的运行聚合（插值、lax 模式、最小运行数阈值）

## 适用场景

- 模型集成训练后聚合 loss/accuracy 曲线降噪
- 对比不同训练技术时建立统计显著性
- 将多次实验的指标导出为 CSV/JSON/Excel 做后续分析

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: Combine several TensorBoard runs into one: compute per-step statistics (`mean`, `std`, `min`, `max`, `median` or any
> L11: It reads event files written by PyTorch's `SummaryWriter`, TensorFlow or anything else that logs TensorBoard scalar
> L41: tb-reducer runs/of-your-model* -o output-dir -r mean,std,min,max

## 星数曲线

```mermaid
xychart-beta
    title "janosh/tensorboard-reducer 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 77 --> 79
    line [78, 78]
```

2026-12-03 78 → 2027-01-02 78（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5692652310b1` · [字段定义](../../DATASET.md)*
