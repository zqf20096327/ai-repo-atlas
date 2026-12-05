# JoaquinRuiz/SpecJudge

⭐ 59 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/JoaquinRuiz/SpecJudge) · [官网](https://joaquinruiz.github.io/SpecJudge/) · 个人维护

**面向开发者的 CLI：依据 SDD 规格推荐性价比合适的 AI 模型**

读取 Spec-Driven Development 产物的本地 CLI：解析 constitution.md/spec.md/plan.md/tasks.md 及 AGENTS.md、CLAUDE.md 等上下文文件，由本地 judge 模型（默认经 Ollama）估算项目需求档位，与 data/models.yaml 模型目录交叉评分，输出按适配度排序的模型清单与预算区间。judge 需引用规格原文作证据，引用不存在则整份评估作废；数据不足时区分 Sufficient/Scarce/Insufficient 三种状态。默认全部在本机运行，规格不上传第三方服务；judge 也可改接 OpenAI 兼容端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 judge 评分，要求引用规格原文并校验引用真实存在
- 支持 single/escalating 两种执行模式输出预算区间
- judge 可改接 llama.cpp、vLLM、LM Studio 等 OpenAI 兼容端点
- 读取 spec-kit 产物、AGENTS.md、.cursorrules 等多种上下文来源

## 适用场景

- 完成规格编写后决定用哪个模型实现项目
- 避免为简单任务购买过强模型或因模型不足返工
- 在不上传规格的前提下本地完成模型选型

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L44: SpecJudge puts that decision at the one moment it's cheapest to make it: the specs exist, but
> L50: Ollama 0.5.0+ with at least one local model. The version matters:
> L155: The judge estimates how demanding your project is across a few dimensions. Declarative rules in

## 星数曲线

```mermaid
xychart-beta
    title "JoaquinRuiz/SpecJudge 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-13", "2026-11-16", "2026-12-04", "2026-12-05"]
    y-axis "stars" 58 --> 62
    line [59, 61, 60, 59, 59]
```

2026-11-02 59 → 2026-12-05 59（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `35f4f64ec372` · [字段定义](../../DATASET.md)*
