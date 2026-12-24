# BESSER-PEARL/llm-agora

⭐ 11 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/BESSER-PEARL/llm-agora) · [官网](https://llm-agora.besser-pearl.org/) · 组织维护

**多 LLM 答案的治理选型演示应用：评审盲投+可执行策略**

BESSER 项目的演示应用：多个 solution agent 独立回答同一 prompt，1–9 个盲评 reviewer 投票，应用将策略设置编译为 Governance DSL 并由决策引擎计票选出获胜答案。支持 plurality/majority/absolute majority/leader-driven 四类预设策略、可上传 32KB 策略文件、失败评审阶段恢复与离线模拟演示。React/TypeScript 前端加 Python/FastAPI 后端，llm_agora Python 包可脱离网站独立复用。运行仅存内存，无持久队列与加权投票。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Governance DSL 与可执行决策引擎（选择投票 API）
- 4 类投票/领袖策略预设，阈值可配至一致通过
- 盲评机制：隐藏 provider 身份与其他评审人选择
- 离线演示无需连接模型 provider 即可体验策略选答

## 适用场景

- 对比多个 LLM agent 对同一 prompt 的答案并由策略自动裁决
- 研究可执行治理策略在多智能体协作中的应用
- 用 llm_agora Python 包为其他项目集成评审与选答流程

## 场景标签

`多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: LLM Agora is a demonstrator for exploring how governance policies select among answers written by LLM agents.
> L5: The app translates the policy settings into Governance DSL, and the Governance Decision Engine evaluates the ballot.
> L99: The app uses a React/TypeScript frontend, a Python/FastAPI HTTP adapter, and the reusable llm-agora Python package.

## 星数曲线

```mermaid
xychart-beta
    title "BESSER-PEARL/llm-agora 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-10 10 → 2026-12-24 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `65e703523c94` · [字段定义](../../DATASET.md)*
