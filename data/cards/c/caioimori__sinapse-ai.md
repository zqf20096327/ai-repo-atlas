# caioimori/sinapse-ai

⭐ 14 · JavaScript · MIT · 推送 2026-11-09 · [GitHub](https://github.com/caioimori/sinapse-ai) · [官网](https://www.npmjs.com/package/sinapse-ai) · 个人维护

**为 Claude Code/Codex 项目安装 agent 编排框架（17 squads、172 agents）**

通过 npm 安装的编排框架，向项目目录写入 agents、skills、规则与质量门，使 Claude Code 与 Codex 两类 CLI 共享同一目录、流程与角色权限。机制包括 11 条章程的治理规则、hooks 与校验器实现的质量门、按角色路由到专家 agent 的编排器（briefing→路由→story→实现→QA→交付）。要求 Node.js 18+、npm 9+ 及至少一个受支持的 CLI。重装可保留项目自有内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个 squads、172 个 agents 的目录，生成 Claude Code 与 Codex 双原生界面
- 11 条治理章程通过 hooks 与校验器转化为实际质量门
- 两层 CLI 的适配器经一致性校验，更换 provider 不改工作契约
- 四层所有权模型区分核心/模板/配置/项目资产

## 适用场景

- 新产品从 discovery 到实现与 QA 门的全流程协作
- 存量代码库在改动前做债务与风险诊断
- 安全场景下做威胁建模与 secrets 校验
- 规范化 GitHub Flow、CI 与发布流程

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L25: SINAPSE AI é um framework de orquestração que instala agentes, skills, regras e
> L29: Ele não substitui sua CLI ou sua LLM. Ele transforma uma sessão de IA em um
> L84: O catálogo canônico gera superfícies nativas para as duas CLIs. Os adapters são

## 星数曲线

```mermaid
xychart-beta
    title "caioimori/sinapse-ai 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-30 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `20b2179f7ba9` · [字段定义](../../DATASET.md)*
