# zwolf25/tokenminning

⭐ 38 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/zwolf25/tokenminning) · [官网](https://medium.com/@zwolf25) · 个人维护

**面向 AI 系统的上下文工程方法论：最大化每 token 智能密度**

一套上下文工程设计哲学及配套审计工具：核心是通过按需检索、压缩冗余、结构化表达和分级升级阶梯（本地缓存→stub 指针→按需读取），让模型只在需要时获得所需上下文，而非削减 token 总量。仓库提供 7 条原则、12 种技术模式、约 10 个案例研究与若干 stdlib Python 只读审计脚本（测量会话加载内容、上下文成本），数据来自生产 Second Brain 工作流。面向使用 Claude Code 等 coding agent 的开发者；案例数据多为私有，README 自身标注不可复核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 7 条上下文工程原则与 12 种技术模式（Stub Pattern、Escalation Ladder、Compaction 等）
- stdlib Python 只读审计脚本，测量每次会话加载的上下文
- 分级检索阶梯：本地缓存→stub 查找→按需读取，默认不加载
- 10 个案例研究，README 标注 measured/estimated/single run/illustrative 证据级别

## 适用场景

- 优化 Claude Code 的 CLAUDE.md 配置与常驻上下文体积
- 为知识库/wiki 管道设计按需检索与压缩策略
- 审计并归因 LLM 会话的 token 成本
- 为文档处理管道设计零 token 二进制转换流程

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L44: Tokenminning is a design philosophy; the tools here measure it on your own setup. Three steps, about five minutes:
> L55: ## Principles
> L76: > These principles emerged from production Second Brain workflows at a product organization, not theoretical specul

## 星数曲线

```mermaid
xychart-beta
    title "zwolf25/tokenminning 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-12-04", "2026-12-09", "2026-12-12"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-11-13 36 → 2026-12-12 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e73dec801257` · [字段定义](../../DATASET.md)*
