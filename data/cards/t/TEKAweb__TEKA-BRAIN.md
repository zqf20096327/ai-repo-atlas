# TEKAweb/TEKA-BRAIN

⭐ 4 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/TEKAweb/TEKA-BRAIN) · 个人维护

**离线优先的实验性认知架构研究系统（Python）**

以 Q-learning/Watkins Q(λ) 为核心、在 9×9 GridWorld 中学习的实验研究系统，围绕核心实现 14 阶段认知循环、四种记忆系统（基于版本化 SQLite）、中央仲裁引擎、例程注册表、轻量规划器与元认知校准弃权。每个能力均附带验证实验，负面结果公开记录，明确不做 AGI 或意识声明。面向认知架构研究者，pip 可安装，唯一运行时依赖为 NumPy，安装包无网络 I/O。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 14 阶段可替换的认知循环与四记忆系统（SQLite 版本化存储、迁移、损坏隔离、备份恢复）
- 中央仲裁引擎：信任/效用/风险/不确定性打分、Soar 式冲突消解、类型化弃权
- 16 个注册实验（E1–E16）可复现运行，结果 JSON 携带预注册标准
- 离线优先：包无网络 I/O，外部 AI 边界默认禁用且拒绝路径有测试

## 适用场景

- 研究认知架构组件在强化学习任务中的可测行为效应
- 复现消融实验与跨运行时确定性验证
- 在教学或原型中探索记忆、元认知与仲裁机制

## 场景标签

`强化学习` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L18: > **TEKA BRAIN (generation TEK01)** is a lightweight, **offline-first** cognitive architecture
> L42: A Q-learning / Watkins Q(λ) core learns in a 9×9 GridWorld family. Around it:
> L51:  (TEK01.6, lessons drawn from Soar / ACT-R / OpenCog / Nengo);

## 星数曲线

```mermaid
xychart-beta
    title "TEKAweb/TEKA-BRAIN 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-19"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-17 4 → 2026-12-19 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a59df03cc081` · [字段定义](../../DATASET.md)*
