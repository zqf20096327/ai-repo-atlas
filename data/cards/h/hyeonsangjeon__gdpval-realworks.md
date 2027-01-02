# hyeonsangjeon/gdpval-realworks

⭐ 30 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/hyeonsangjeon/gdpval-realworks) · [官网](https://hyeonsangjeon.github.io/gdpval-realworks/) · 个人维护 · 中文 README

**评测 LLM 处理 220 项真实职业任务的可复现基准与证据看板**

面向 LLM 评测者的开源基准项目：基于 GDPVal Gold Subset（9 行业 44 职业、220 项真实专业任务），要求模型产出电子表格、报告、演示文稿等可审阅工件而非纯文本回答。提供 YAML 定义实验、GitHub Actions 执行、工件校验、Self-QA、独立 rubric 外部评分五信号分离的流程，并以 React 静态看板呈现分数、失败分析与成本记录。云端批量运行需 Azure OIDC、HF 写令牌与 API 预算；本地看板与结果检查无需云凭据、不调用模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 220 项真实职业任务、9 行业 44 职业的 Gold Subset 基准
- 执行完成度、工件完整性、Self-QA、外部评分四类信号分开记录
- Docker 沙箱执行模式：禁网、资源限制、答案密钥锁定
- 实时证据看板展示任务分数、运行对比与逐任务成本记录

## 适用场景

- 在真实职业任务上评测多个 LLM 并横向对比评分
- 复现他人实验并检查工件与失败原因
- 以看板审阅各模型的评分、成本与失败分析

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Benchmark LLMs on real expert work, not toy prompts.
> L6:  A reproducible experiment pipeline and evidence dashboard for the GDPVal Gold Subset: 220 tasks across 9 sectors an
> L91: **configure -> execute -> preserve evidence -> grade -> compare**. A YAML file

## 星数曲线

```mermaid
xychart-beta
    title "hyeonsangjeon/gdpval-realworks 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-16", "2027-01-02"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-12-03 29 → 2027-01-02 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `1114abd90cce` · [字段定义](../../DATASET.md)*
