# intel/dokimi

⭐ 44 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/intel/dokimi) · 组织维护

**评估 agent 上下文（技能/文档/指引）是否有效的 A/B 测评工具**

面向 agent 技能作者、仓库维护者与评测人员的测评工具：在开关上下文的成对条件下运行同一批任务，用同一评分器比较结果并给出 p 值与任务级证据；支持技能声明的新颖性分析（无/有技能两次提问+另一模型评分，四象限归类）、静态检查、路由与加载检测、以及带 CI 门禁（--fail-on=fail）的仓库扫描。扫描不调用模型；agent 实验需所选 provider 或已登录 harness，可执行任务需容器环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 成对 on/off 条件对比 + 统一评分器与 p 值差异判定
- 技能声明新颖性 2x2 分析：added/redundant/missing/degraded
- 仓库扫描无需模型调用，可用 --fail-on=fail 接入 CI 门禁
- 39 张功能卡片文档，标注已发布与未完成能力

## 适用场景

- 判断某个技能或文档对 coding agent 是否真的有帮助
- 技能作者定位哪些声明是新增、冗余或降级内容
- 仓库维护者用 CI 门禁拦截损坏的指引
- 评测人员记录不同模型/harness 下的基线与复测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: Find out whether your agent's skills, documentation and repository instructions improve its work. Dokimi runs the sa
> L45: pip install dokimi

## 星数曲线

```mermaid
xychart-beta
    title "intel/dokimi 星数(近 13 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 7 --> 47
    line [10, 11, 12, 20, 29, 37, 38, 39, 40, 41, 42, 44, 44]
```

2026-10-31 10 → 2026-12-06 44（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `729191858da9` · [字段定义](../../DATASET.md)*
