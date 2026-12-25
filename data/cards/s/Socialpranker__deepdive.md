# Socialpranker/deepdive

⭐ 251 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Socialpranker/deepdive) · [官网](https://socialpranker.github.io/deepdive/) · 个人维护

**为 Claude Code 提供带引用溯源的结构化研究报告流程**

一个安装到 Claude Code 的技能包，将"研究某主题"的请求转为 13 阶段流程：问题重构、计划评审门、并行子代理搜索、来源三角验证、对抗性红队审查与决策走查。每条结论附来源文件与逐字引用，产出 plan.md、claims.csv、memo.md 等文件工件，脚本 validate_phases.py 会校验各阶段工件是否齐全。支持中英俄三种语言的报告输出，也可手动加载 SKILL.md 用于其他 LLM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 阶段流程，每条结论链接到具体来源与逐字引用
- plan-review 门与证据过滤（CRAG 式相关性分类）、忠实性验证（SUPPORTED/PARTIAL/UNSUPPORTED 判定）
- 106 种报告块、29 个搜索频道、460+ 统计来源目录与 1072 个端点的信号注册表
- 多模型路由：Opus/Sonnet/Haiku 按阶段分配，并预估成本

## 适用场景

- 需要每条事实可溯源的研究报告
- 在 Claude Code 会话中深入调研一个技术选型问题
- 验证某个假设是否成立并记录推理过程

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: ### A structured meta-research skill for Claude Code
> L29: A Claude Code skill that turns **"research this topic"** into a ** 13 -phase pipeline** with hypothesis testing, pa
> L31: The output is a folder you can return to in a month. Every claim traces to a specific source file. The plan documen

## 星数曲线

```mermaid
xychart-beta
    title "Socialpranker/deepdive 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-23", "2026-12-25"]
    y-axis "stars" 250 --> 259
    line [258, 257, 252, 251, 252, 251, 252, 253, 252, 251, 251]
```

2026-11-26 258 → 2026-12-25 251（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `eb55003dc4de` · [字段定义](../../DATASET.md)*
