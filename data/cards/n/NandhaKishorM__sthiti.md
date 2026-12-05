# NandhaKishorM/sthiti

⭐ 130 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/NandhaKishorM/sthiti) · [官网](https://sthiti.embedding.in) · 个人维护

**给研究者的持续学习实验框架：冻结模型在使用中被逐条校验地学习**

实现一种免梯度下降的持续学习方法：冻结语言模型答题时读取第 46 层隐状态，用三个闭式线性探针判断对错、模型选择与主题，构造按主题门控的"课程"写入前向过程，仅当在 2,400 道保留题上修复数明显多于破坏数时保留。仓库含方法文档、代码、全部运行日志与失败记录，只适用于多选题场景，基准分数（GPQA Diamond/MMLU-Pro/HLE）在实验前后基本不变。附 pytest 测试与单卡 B200 约 45 分钟的复现命令。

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

- 闭式线性探针（正则化线性判别）读取隐状态，无需梯度下降
- 每条课程单独存储，可单独测试或移除
- 保留课程需通过固定−破坏统计检验与跨主题无害检验
- 保留全部运行日志与未奏效方法的记录

## 适用场景

- 复现论文中的持续学习实验结果
- 研究推理时干预与模型内部状态探针
- 在多选题任务上验证带校验的在线学习流程

## 场景标签

`科研工具` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L36:  One lesson inside the model: the question passes through the frozen model; the state after each option at layer 46
> L113:  pip install -e . # numpy, torch, transformers, datasets
> L115:  python -m sthiti.run # the run behind the table above: one B200, about 45 minutes

## 星数曲线

```mermaid
xychart-beta
    title "NandhaKishorM/sthiti 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 39 --> 138
    line [47, 112, 130]
```

2026-12-03 47 → 2026-12-05 130（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `5347d2b3a33f` · [字段定义](../../DATASET.md)*
