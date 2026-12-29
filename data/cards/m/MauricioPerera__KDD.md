# MauricioPerera/KDD

⭐ 14 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/MauricioPerera/KDD) · [官网](https://mauricioperera.github.io/KDD/) · 个人维护

**人机协作开发方法模板：知识节点+契约治理 AI 代理**

一个可直接克隆的开发方法模板，包含两个核心机制：OKF（以带 YAML frontmatter 的 markdown 节点组织知识、设计与架构）与 CCDD（用确定性契约与阈值治理临时性 AI 代理的开发行为）。模板自带契约校验脚本（纯 stdlib，无 LLM、无网络）、规则引擎、上下文装配器、Git 任务 CLI，以及可视看板 KDD-Board（Kanban、WebMCP 桥、密钥保管）。校验器不依赖模型调用，代理只需读取 `.agents/AGENTS.md` 遵循契约。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性契约校验器：纯 stdlib 实现，无 LLM 调用与网络依赖
- OKF 知识格式：markdown+YAML frontmatter 的可索引知识节点
- 8 个声明式 MCP 工具经 WebMCP 桥暴露给浏览器中的代理
- KDD-Board 可视看板（Node 24+ / Python），含五阶段任务流与 Blind Secrets Vault

## 适用场景

- 团队与 AI 编码代理协作时，用契约约定任务范围与验收测试
- 将安全/合规/隐私/可访问性等审计发现纳入同一套声明式规则引擎治理
- 为新项目快速初始化一套带 CI 校验的知识库与任务流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Knowledge-Driven Development** is a way to build software with people and AI agents. The team keeps project decisi
> L33: - **CCDD (Contract-Driven Development):** A methodology for governing development with ephemeral AI agents through 
> L48: - `scripts/validate_contracts.py`: Deterministic contract validator (stdlib, no LLM, no network).

## 星数曲线

```mermaid
xychart-beta
    title "MauricioPerera/KDD 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-29"]
    y-axis "stars" 11 --> 15
    line [12, 14, 14]
```

2026-11-30 12 → 2026-12-29 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5b1e75a2a0ca` · [字段定义](../../DATASET.md)*
