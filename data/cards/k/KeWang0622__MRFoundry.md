# KeWang0622/MRFoundry

⭐ 36 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/KeWang0622/MRFoundry) · [官网](https://kewang0622.github.io/slides/mrfoundry/) · 个人维护

**面向 MRI 科研 agent 的开源技能包：领域知识+工具+研究记忆**

MRFoundry 是供编程型研究 agent 使用的开源技能包，覆盖 MRI 物理、序列设计、图像重建与扩散分析。技能以 Markdown 指令与辅助脚本形式组织，配合项目记忆目录 .mrfoundry/ 记录实验、偏好与经验教训；改进通过研究者评审的 PR 回写共享技能包，不训练模型权重。科研工具（PyPulseq、KomaMRI、BART、MRtrix3 等）需另行安装，由 agent 按技能指引在隔离环境中配置。研究者设定问题并评估结论，agent 负责规划、执行与检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 类 MRI 技能：研究流程、序列设计、重建、深度学习重建、扩散 MRI、硬件等
- .mrfoundry/ 项目记忆：检索→执行→评估→更新→复用循环
- 研究者评审驱动的技能改进机制，改进知识而不改模型权重
- 论文写作指南支持 MRM/MICCAI/JMRI/IEEE TMI 投稿流程

## 适用场景

- 让编码 agent 设计并仿真 MRI 序列后重建数据
- 规划可复现的 MRI 重建对比研究
- 整理实验记录并起草期刊论文计划
- 为 DWI/DTI 分析选择工具与验证流程

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: **MRFoundry is an open-source skill package for research agents working across MRI physics, acquisition, reconstruct
> L42: Choose individual skills or the full package. Browse the skills directory. These are Markdown instructions and supp
> L116: A lesson should change a concrete decision in the next task, then be checked again. Keep user preferences separate

## 星数曲线

```mermaid
xychart-beta
    title "KeWang0622/MRFoundry 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-15", "2026-12-03", "2026-12-05", "2026-12-08"]
    y-axis "stars" 30 --> 37
    line [31, 32, 33, 35, 36, 36]
```

2026-11-08 31 → 2026-12-08 36（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `60e4a64c6ee0` · [字段定义](../../DATASET.md)*
