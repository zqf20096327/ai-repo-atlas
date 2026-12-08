# kims6305-bjk/pareto-measurement-gates

⭐ 16 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/kims6305-bjk/pareto-measurement-gates) · 个人维护

**判断是否采纳 AI 自改进候选的帕累托门控与测量纪律技能**

以 SKILL.md 形式提供的采纳判定门控：将验证/重试/reviewer/safety filter 等层在质量与运营成本两轴上做 OFF/ON 实测，输出 KEEP/REMOVE/UNRESOLVED 等判定，配套预注册、盲评、McNemar 检验与仪器检定（instrument check）等测量纪律。作者用引用 QA 流水线实测，主探针 P1 被自身门控判废，门控流程的 4 阶段失败记录亦公开。提供 Python 脚本（harness_diet.py 等）可命令行运行，判定前需用户批准才移除层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 帕累托前沿 OFF/ON 实测，输出 KEEP/REMOVE/TEST_THIN/UNRESOLVED 等七种判定
- 预注册→盲评→McNemar 的可复现判定流程，预注册文档执行前提交
- 仪器检定机制：改动测量工具前先验证其检出率（实测 81.8%）
- SKILL.md 供 agent 加载，触发条件重叠时建议组合实测但不自动删除

## 适用场景

- 评估是否给 LLM 流水线再叠加一层验证/reviewer/重试
- 对评测结论做预注册与仪器校验以避免伪改进
- 诊断单次 LLM 评测数字不可复现的原因

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: > **EN:** A gate that decides whether to adopt a self-improvement candidate by its Pareto front (quality vs. cost), 
> L45: 이 `SKILL.md`를 로드한 에이전트는 먼저 활성 하네스의 `trigger / failure_domain / action / cost / evidence`를
> L66: ```

## 星数曲线

```mermaid
xychart-beta
    title "kims6305-bjk/pareto-measurement-gates 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-05 15 → 2026-12-08 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `4a6a18beb316` · [字段定义](../../DATASET.md)*
