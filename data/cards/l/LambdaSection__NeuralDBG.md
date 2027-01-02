# LambdaSection/NeuralDBG

⭐ 26 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/LambdaSection/NeuralDBG) · [官网](https://lambdasection.github.io/NeuralDBG/) · 个人维护

**PyTorch 训练调试库：定位失败根因的层与步**

本地优先的 MIT 许可 Python 库，通过包裹任意 nn.Module 安装 forward/backward 钩子，将训练动态转为语义事件并构建跨层与步的因果链，输出带层与步定位的排序假设。检测范围涵盖梯度消失/爆炸、死神经元、激活饱和、优化器不稳定、数据异常与样本独立性问题。提供 CLI 自动注入钩子生成报告，可导出到零依赖 Aquarium 查看器与 Mermaid 因果图，并带 W&B、PyTorch Lightning 回调与 NeuralPrune 冗余诊断模块。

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

- forward/backward 钩子捕获语义事件并构建跨层与步的因果链
- detect 梯度健康、激活状态、优化器稳定性、数据异常、样本独立性五类故障
- CLI `neuraldbg run` 自动注入钩子并打印报告
- 导出零依赖 Aquarium HTML 查看器与 Mermaid 因果图

## 适用场景

- 训练中出现 loss 尖峰或 NaN 时定位起始层与步
- 调试消失/爆炸梯度与死神经元问题
- 排查 MoE 专家与低秩权重的冗余（NeuralPrune）
- 结合 W&B 或 Lightning 回调在现有训练流程中接入诊断

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L3: **Causal debugging for PyTorch training.** NeuralDBG hooks into your training loop, turns training dynamics into sem
> L16: NeuralDBG is a local-first, MIT-licensed Python library. Wrap any `nn.Module` with `NeuralDbg`, keep your training 
> L107: neuraldbg run train.py                                # auto-inject NeuralDBG hooks and print a report

## 星数曲线

```mermaid
xychart-beta
    title "LambdaSection/NeuralDBG 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-03 26 → 2027-01-02 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d163e5f3fbfb` · [字段定义](../../DATASET.md)*
