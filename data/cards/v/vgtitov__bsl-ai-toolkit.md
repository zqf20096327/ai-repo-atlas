# vgtitov/bsl-ai-toolkit

⭐ 36 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/vgtitov/bsl-ai-toolkit) · 个人维护

**1C:Enterprise 开发者的 AI agent 工具集：规则、技能与 MCP 服务器**

面向 1C:Enterprise 8.3 (BSL) 开发的 AI agent 工具集，提供规则（AGENTS.md）、技能（SKILL.md）与多个 MCP 服务器：onec-code 按真实配置源码检索、bsl-ls 每次修改后取 BSL Language Server 诊断、onec_metadata 以确定性引擎做 byte-perfect 元数据修改并在测试库 round-trip 校验。参考实现为 Claude Code，其他 agent 经适配器接入。需 Python 3.11+、git、uv、java、rg 与配置源码导出；文档为俄文，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- onec-code 按真实配置与扩展源码检索而非依赖模型记忆
- onec_metadata 确定性 byte-perfect 元数据修改，测试库 round-trip 校验
- agent-agnostic：Claude Code 为主，OpenCode/Cursor/Copilot 等 10 余个 agent 经适配器接入
- 附带 Jira/Confluence/Zabbix/Kafka/Prometheus 集成脚本与 MCP 工具

## 适用场景

- 让 AI agent 基于项目真实 1C 源码写代码而非凭记忆猜测
- 以校验过的确定性方式修改表单/СКД/元数据
- 受限 LLM 访问环境（俄罗斯网络）下配置多 provider 接入

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: Набор **правил, скиллов и MCP-серверов** для разработки на **1С:Предприятие 8.3 (BSL)** с ИИ-агентом. Агент ищет по
> L11: (формы, СКД, реквизиты) детерминированным движком с проверкой в тестовой базе. Эталонная реализация — Claude Code;
> L42: > **Три оси переносимости:** **AGENTS.md** (правила) + **SKILL.md** (навыки) + **MCP** (инструменты); остальные аге

## 星数曲线

```mermaid
xychart-beta
    title "vgtitov/bsl-ai-toolkit 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-29", "2026-12-09"]
    y-axis "stars" 33 --> 38
    line [34, 35, 36, 37, 36, 36]
```

2026-11-10 34 → 2026-12-09 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `21c4c9393283` · [字段定义](../../DATASET.md)*
