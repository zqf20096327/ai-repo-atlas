# professorpalmer/kintsugi-method

⭐ 25 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/professorpalmer/kintsugi-method) · [官网](https://doi.org/10.5281/zenodo.24455575) · 个人维护

**定位 LLM agent 决策错误并在最便宜层面修复的方法论文与证据档案**

一份研究报告与证据档案，不是软件产品：提出一套方法，定位 LLM agent 在任务中做出错误决策（行动、提问、放弃）的具体点位，将平均指标掩盖的决策习惯冻结、重放并归因，然后在提示词、服务栈或权重三个层面中选择成本最低的一层修复。主体围绕 2.5-bit 量化模型展开。附证据行、预注册判断线、复现脚本（CPU only）与版本更新日志。面向从事 agent 评测与量化研究的科研人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冻结并重放 agent 决策错误点位，逐点定位成因
- 在 prompt/serving/weights 三层中选择成本最低的修复层
- 全部结论引用证据行并由预写的判断线约束
- 提供 CPU only 的统计与图表复现路径

## 适用场景

- 排查 agent 在基准测试总分掩盖下的单点决策错误
- 评估量化模型在具体任务点位的决策一致性
- 复现论文中的统计结果与图表

## 场景标签

`模型评测` `模型量化` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L1: # The Kintsugi method
> L8: **Status.** This is the long project report and evidence archive of the Kintsugi work. Version 1.5 corrects version
> L44: In the paper, every number cites a row of `evidence/EVIDENCE.md` as [E#.#], and every claim

## 星数曲线

```mermaid
xychart-beta
    title "professorpalmer/kintsugi-method 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-12", "2026-12-15", "2027-01-01", "2027-01-02"]
    y-axis "stars" 20 --> 26
    line [21, 22, 23, 24, 25, 25]
```

2026-12-04 21 → 2027-01-02 25（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `581e58d06786` · [字段定义](../../DATASET.md)*
