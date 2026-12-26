# PolyU-VCLab/CodeasAgent

⭐ 9 · 推送 2026-12-03 · [GitHub](https://github.com/PolyU-VCLab/CodeasAgent) · 组织维护

**论文仓库：元智能体自动演化文生图 agent 为可执行程序**

香港理工大学与 OPPO 研究院的论文项目页：将 T2I agent 表示为单个可执行 Python 程序（固定接口 T2IAgent），由元智能体通过诊断-修订-评估循环自动演化该程序——VLM 按九项规则清单审计生成图像，元智能体从演化记忆检索先例并做局部代码编辑，通过定向验证与 2×2 配对比较双门控后接受变更。演化所得程序部署时冻结。README 提供方法说明、五基准评测表、arXiv 链接与 BibTeX，未给出安装运行说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整个 T2I agent 表示为单一可执行 Python 程序
- 元智能体演化循环：VLM 诊断报告、演化记忆先例检索、局部代码编辑
- 双门控接受机制：定向验证 + 2×2 配对比较（δ=5）
- 提供 arXiv:2612.03558 论文链接与引用 BibTeX

## 适用场景

- 查阅以代码形式自动演化 T2I agent 的方法细节
- 复现论文中的五基准评测结果
- 引用该论文的元智能体演化框架

## 场景标签

 · 领域:AI 研究/文生图 Agent

## 证据(README 行号)

> L3:  Code-as-Agent: A Meta-Agent Automatically Evolving T2I Agents as Executable Programs
> L14:  Preprint
> L89: Paper: **arXiv:2612.03558** — <https://arxiv.org/abs/2612.03558>

## 星数曲线

```mermaid
xychart-beta
    title "PolyU-VCLab/CodeasAgent 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-23", "2026-12-26"]
    y-axis "stars" 6 --> 10
    line [7, 8, 9, 9]
```

2026-12-04 7 → 2026-12-26 9（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `10af21d13811` · [字段定义](../../DATASET.md)*
