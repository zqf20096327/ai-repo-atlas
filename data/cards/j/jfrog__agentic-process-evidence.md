# jfrog/agentic-process-evidence

⭐ 19 · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/jfrog/agentic-process-evidence) · 组织维护

**为组织治理 AI agent 参与 SDLC 流程的取证标准**

由 JFrog 提出的规范提案（standard），定义如何把 agent 会话信息绑定到 SDLC 实体（commit、artifact、应用版本），使 AI 参与的开发过程具备可审计的 provenance。核心模型包含三个构件：会话日志工件（BOM）、基于 in-toto 的通用 agentic process evidence、以及 code-development/pr-review/session-alignment 等具体实现。支持 policy-as-code 校验、人工监督标记、按 EU AI Act 等法规的留存对齐。README 以规范定义为主，字段定义位于 spec/ 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 定义 Session/Process 两层概念模型及 evidence 与 SDLC 实体的绑定方式
- 基于 in-toto 的 provenance 模型，predicateType 为 agentic-process
- 支持 policy-as-code 校验（模型/工具白名单、owner、人工审查）与 SLSA 式证据采集
- 引用 EU AI Act Art. 19 的至少 6 个月留存要求

## 适用场景

- 组织对 AI 辅助提交、审查、发布做治理与审计
- 追查受恶意 MCP server 影响的所有发布
- 仅对识别出风险的提交追加人工审批

## 场景标签

 · 领域:软件工程治理/AI 治理

## 证据(README 行号)

> L3: A proposed standard for **evidencing agentic processes**.
> L6: This repository defines how to bind agent session information to SDLC entities (commits, artifacts, application vers
> L8: Entity definitions live under spec/.

## 星数曲线

```mermaid
xychart-beta
    title "jfrog/agentic-process-evidence 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 14 --> 20
    line [15, 17, 18, 19, 19]
```

2026-11-25 15 → 2026-12-24 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6292540c69ec` · [字段定义](../../DATASET.md)*
