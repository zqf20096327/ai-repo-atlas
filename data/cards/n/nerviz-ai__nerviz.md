# nerviz-ai/nerviz

⭐ 13 · Java · Apache-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/nerviz-ai/nerviz) · 个人维护

**为 Spring Boot 的 Claude Code 提供 AI 治理与项目生成 harness**

Nerviz 是运行在 Claude Code 之上的 agent harness：以九个 YAML 架构蓝图（六边形、整洁架构、分层等）作为数据，通过 /init-project 面谈并从 Spring Initializr 生成 Spring Boot 项目；/new-feature 按层产出规格、经用户批准并冻结后才由受限 executor agent 写码。hooks 在写入时拒绝越权路径、禁用导入与对已批准规格的修改，每次运行输出时间、token 与文件审计报告。生成项目自带完整 harness 与 CI，/arch-adopt 可接入既有项目。要求 JDK 21+、git、curl，无 Python/Node 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九种架构以 YAML 蓝图为数据，新增架构不改 prompt
- hooks 在写入时强制执行写域、禁用导入与冻结规格
- 版本来自 Spring Initializr，不从模型记忆读取
- 每次运行留下含 token、文件清单与调用链的审计报告

## 适用场景

- 用 Claude Code 按 DDD/六边形等蓝图生成 Spring Boot 项目
- 约束 AI 写码不越出架构分层与依赖方向
- 将 harness 接入既有 Spring Boot 项目并做平台升级

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L77: The working definition in 2026 is *agent = model + harness*. Claude Code supplies the
> L88: framework like LangGraph or Spring AI: those build agents, and this repository constrains

## 星数曲线

```mermaid
xychart-beta
    title "nerviz-ai/nerviz 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-18", "2026-12-30"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-01 12 → 2026-12-30 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d68968de26de` · [字段定义](../../DATASET.md)*
