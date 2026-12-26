# Isaac-Kwon/lawlean

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Isaac-Kwon/lawlean) · [官网](http://lawlean.isaack.dev/) · 个人维护

**把韩国法令语料形式化为 Lean 4 代码的法律计算流水线**

面向韩国法令语料（legalize-kr：法律、行政规则、地方条例、判例与修订历史）的处理流水线：先经 19 个规则阶段构建引用图、做法律专项检查（准用/视为推定/时期规定等），再由 LLM 批量产出中间表示并生成 Lean 4 代码；带 33 类缺陷交叉校验、LLM 吞吐与准确性基准脚本、引用网络可视化仪表盘。支持 Ollama 或 OpenAI 兼容后端，断点续跑，需约 30 GB 磁盘与 16 GB+ 内存，LLM 阶段耗时数天至数周。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则阶段构建引用图与 19 项法律专项检查（03d/03e 等）
- LLM 批量产出中间表示与 Lean 4 代码，33 类缺陷 Python+Lean 交叉校验
- LLM 基准脚本测量吞吐、schema 错误、语言混杂、伪造 ID 等准确性信号
- 支持 Ollama 与 OpenAI 兼容后端（vLLM），可断点续跑

## 适用场景

- 将韩国成文法令批量形式化为可机检的 Lean 4 表达
- 分析法令修订历史对引用链的破坏（drift/snapshot）
- 研究特定法条的概念关联与引用网络可视化
- 对法令形式化 LLM 输出做准确性基准与金标比对

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3: Lawlean turns the Korean statute corpus (legalize-kr: statutes, administrative rules, local ordinances, precedents, 
> L18: - **Order:** clone sources → 19 rule-based stages (01–03g, 06 collect, 07 dashboards) → LLM batch (04) → conflict r
> L59: `server/` has scripts to tune Ollama or switch to vLLM (OpenAI-compatible, `LAWLEAN_BACKEND=openai`). See server/RE

## 星数曲线

```mermaid
xychart-beta
    title "Isaac-Kwon/lawlean 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-15", "2026-12-21", "2026-12-26"]
    y-axis "stars" 10 --> 17
    line [11, 14, 15, 16, 16]
```

2026-12-12 11 → 2026-12-26 16（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `73ec503f93f2` · [字段定义](../../DATASET.md)*
