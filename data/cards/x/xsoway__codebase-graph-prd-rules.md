# xsoway/codebase-graph-prd-rules

⭐ 63 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/xsoway/codebase-graph-prd-rules) · [官网](https://xsoway.github.io/codebase-graph-prd-rules/) · 个人维护 · 中文 README

**给 AI agent 用的技能包：把代码库转成可溯源的业务规则文档**

包含两个面向 AI agent 的技能包（codebase-graph-business-rules 全项目级、codebase-graph-module-rules 单模块级），供产品、运营、QA 等非开发角色获取源码可溯源的业务规则文档。执行 5 阶段 SOP：构建/复用 Graphify 代码图、追踪多语言调用链（Java/Spring、Go、TypeScript/Node、Python）、审计 6 类隐式规则、逐条对照源码/SQL/配置，并通过 verify_rules_doc.py 质量门校验 file:line 真实性、Mermaid 语法与占位符。仅分析与写文档，不修改业务系统；无凭据时回退到结构图+源码审查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 证据分级：Source-verified / EXTRACTED / INFERRED 分别标注，图推边仅作线索
- verify_rules_doc.py 自动校验真实文件行号、必需章节、Mermaid 语法与 BR↔TC 覆盖
- Incremental Diff Mode 基于 git diff 只刷新受影响模块并输出规则变更清单
- 零第三方依赖（Python 3.9+ 标准库），支持中文提示词交互

## 适用场景

- 梳理全项目业务规则作为 PRD 基线
- 针对单个模块深挖排序/并发/回滚等规则并生成 P0/P1 测试矩阵
- 小改动后基于 git diff 增量更新规则文档与回归清单

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: `codebase-graph-prd-rules` is a set of two complementary AI-agent **skills** that turn project source code into det
> L20: Both skills follow a **5-Phase Execution SOP** and strict evidence boundary — build or reuse a **Graphify** code gr
> L24: - **`codebase-graph-business-rules`** — *whole-project* business rules (auto-sharding for >8-module repos + **Incre

## 星数曲线

```mermaid
xychart-beta
    title "xsoway/codebase-graph-prd-rules 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-26", "2026-12-30"]
    y-axis "stars" 57 --> 65
    line [58, 59, 58, 61, 62, 64, 63, 63]
```

2026-12-01 58 → 2026-12-30 63（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6ab9eca6b4ed` · [字段定义](../../DATASET.md)*
