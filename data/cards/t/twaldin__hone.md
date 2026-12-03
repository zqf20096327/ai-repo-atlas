# twaldin/hone

⭐ 47 · TypeScript · MIT · 推送 2026-11-09 · [GitHub](https://github.com/twaldin/hone) · 个人维护

**用模型驱动的优化循环在固定目标下改进代码/提示的研究引擎**

Hone 是一个实验性优化引擎：用户给出带基线的任务、评估器与预算，模型驱动的优化器在沙箱内提出修改，独立的可信评估代码在钉定镜像中量化每个候选，仅保留实测优于基线的结果——写代码方不能给自己打分。任务打包为 capsule（含目标、镜像、评估命令、预算与防作弊的排序准入检查）。需 Node 20+/pnpm，真实运行需 Docker 与 OpenAI 兼容模型端点。定位为研究代码，尚未打包为正式工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 优化器与可信测量分离：写代码者不自评成绩
- capsule 准入检查要求评估器正确排序含陷阱解的四个参考实现
- 支持 campaigns 与递归模式（外层优化器改进内层优化器）
- 公开了带留存证据的实验结果（如 Leduc CFR+ 修复计算量下 q 提升）

## 适用场景

- 在固定可测指标下让模型迭代改进一段代码并保留可信收益
- 研究优化器自我改进能否迁移到未见任务
- 需要防过拟合的评估器准入与预算控制的自动改进实验

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: Hone is an experimental engine for improving code against a fixed, measurable objective. You give it a task with a b
> L27: 2. **Proposal.** The **optimizer** (`optimizer/`) asks a model-backed coding worker to edit the mutable files insid

## 星数曲线

```mermaid
xychart-beta
    title "twaldin/hone 星数(近 2 点)"
    x-axis ["2026-10-31", "2026-12-03"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-10-31 47 → 2026-12-03 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `398043571d30` · [字段定义](../../DATASET.md)*
