# janosh/tensorboard-reducer

⭐ 78 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/janosh/tensorboard-reducer) · [官网](https://pypi.org/project/tensorboard-reducer) · 个人维护

**对多个 TensorBoard 训练运行做统计归约的工具**

读取多个 TensorBoard run 目录中的事件文件，计算 mean/std/min/max/median 等 numpy/pandas 统计操作，用于模型集成训练时降低 loss/accuracy 曲线噪声、评估性能提升的统计显著性。结果可写回新的 TensorBoard run 或导出 CSV/JSON/Excel。提供 CLI（tb-reducer）与 Python API 两种使用方式，支持 --lax-tags/--lax-steps 等处理不同步数或标签集的选项。可读取 PyTorch 与 TensorFlow 的事件文件，但 README 声明主要在 PyTorch 下测试。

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

- 对多个 TensorBoard run 计算 mean/std/min/max/median 等 pandas 归约操作
- 输出为新的 TensorBoard run 或 CSV/JSON/Excel 文件
- 同时提供 CLI（tb-reducer）与 Python API
- 可读取 PyTorch 与 TensorFlow 事件文件

## 适用场景

- 训练模型集成时聚合多条 loss/accuracy 曲线并降低噪声
- 对比不同模型或训练技巧时建立统计显著性
- 把 TensorBoard 指标导出为 CSV/JSON/Excel 供后续分析

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L11: Compute statistics (`mean`, `std`, `min`, `max`, `median` or any other `numpy` operation) of multiple TensorBoard r
> L24: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "janosh/tensorboard-reducer 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 77 --> 79
    line [78, 78]
```

2026-11-08 78 → 2026-12-08 78（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f91d2919a700` · [字段定义](../../DATASET.md)*
