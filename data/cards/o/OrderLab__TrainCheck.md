# OrderLab/TrainCheck

⭐ 76 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/OrderLab/TrainCheck) · [官网](http://orderlab.io/TrainCheck/) · 组织维护

**AI 训练的观测框架：学习健康运行的不变量以捕获静默训练错误**

TrainCheck 通过追踪 PyTorch API 调用与模型状态变化，先从一次可信的参考运行中学习不变量，再用这些不变量检查新的训练运行，从而在损失曲线或最终指标显现异常之前发现静默训练错误。使用方式为记录参考运行（traincheck-collect）→ 推断不变量（traincheck-infer）→ 检查目标运行并生成 HTML 报告。要求 Python 3.10+，从 PyPI 安装；使用 SGD momentum 的模型追踪需暂时从 main 分支源码安装。项目由密歇根大学团队维护，论文发表于 OSDI 2025，通过 OSDI Artifact Evaluation。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 学习健康运行的不变量并对新运行做检查，捕获静默训练错误
- 追踪 PyTorch API 调用与模型状态变化
- 三步 CLI 工作流：collect → infer → check，输出 HTML 报告
- 支持实时检查与步采样

## 适用场景

- 在长训练任务前用短运行验证训练代码的正确性
- 排查损失曲线显现之前的静默训练 bug
- 对比同一脚本不同设置下的两次运行行为是否一致

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L3:  TrainCheck: Invariant Checking for AI Training
> L8: TrainCheck catches silent training bugs by learning what a healthy run does, then checking a new run against those l
> L58: TrainCheck is under active development. Please join our Discord server, file a GitHub issue, or email traincheck@um

## 星数曲线

```mermaid
xychart-beta
    title "OrderLab/TrainCheck 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-16", "2026-12-18"]
    y-axis "stars" 74 --> 77
    line [75, 76, 76]
```

2026-11-19 75 → 2026-12-18 76（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `53f6f286b5ff` · [字段定义](../../DATASET.md)*
