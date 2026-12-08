# zwolf25/tokenminning

⭐ 37 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/zwolf25/tokenminning) · [官网](https://medium.com/@zwolf25) · 个人维护

**面向 AI 系统的上下文工程方法论与度量工具集**

提出 tokenminning 设计哲学：不追求压缩 token 数量，而是让正确上下文在正确时间到达模型。内容包含 7 条原则、12 种技术模式（Stub Pattern、Grep-before-read、升级阶梯等）、案例研究与效果数据表，并附带 stdlib Python 只读审计脚本用于测量自己环境中的上下文加载情况。适用于优化 Claude Code 等 agent 工作流的上下文架构，数据来自生产环境 Second Brain 工作流，部分数字标注为 illustrative 且无法复核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 条上下文工程原则与 12 种技术模式（检索阶梯、压缩、结构化提取等）
- 附带 stdlib Python 只读审计脚本，测量会话加载的上下文
- 10+ 案例研究与效果数据，标注 measured/estimated/illustrative 证据等级
- 技术指南覆盖 CLAUDE.md、RAG 管道、MCP 工具作用域、记忆系统

## 适用场景

- 优化 Claude Code 会话中始终加载的 CLAUDE.md 配置体积
- 为知识库/RAG 管道设计按需检索而非预加载的架构
- 审计 agent 工作流中的上下文债务与未跟踪成本

## 场景标签

`提示工程` `RAG` `Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L44: Tokenminning is a design philosophy; the tools here measure it on your own setup. Three steps, about five minutes:
> L59: |1|**🔍 Retrieve, don't preload**|Supply relevance on demand|
> L137: |Claude Code & `CLAUDE.md`|Keep config focused; retrieve on demand|

## 星数曲线

```mermaid
xychart-beta
    title "zwolf25/tokenminning 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-04", "2026-12-08"]
    y-axis "stars" 35 --> 38
    line [36, 37, 37]
```

2026-11-12 36 → 2026-12-08 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `18b479875977` · [字段定义](../../DATASET.md)*
