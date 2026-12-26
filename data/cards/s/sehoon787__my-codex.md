# sehoon787/my-codex

⭐ 32 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/sehoon787/my-codex) · [官网](https://sehoon787.github.io/my-codex/) · 个人维护 · 中文 README

**Codex CLI 的多 agent 编排套件：一个安装器配齐 20 个 agent 与技能库**

面向 OpenAI Codex CLI 的 agent harness：安装后提供 Boss 元编排器（经 spawn_agent 将任务路由给 17 个核心 agent 与可选专家 agent）、123 个精选技能（按 core/web 等档案控制暴露面，因 Codex 对技能描述有截断预算）和 3 个 MCP 服务器。安装器以子模块/vendor 方式整合 16 个上游开源项目，并在会话启动时由 hook 构建能力注册表，使 Boss 能发现机器上已安装的全部 agent 与技能，无需配置文件。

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

- Boss 元编排器：意图分类→能力匹配→spawn_agent 委派→独立验证，失败最多重试 3 次
- 会话启动时自动构建能力注册表，覆盖机器上所有已装 agent/技能/MCP 工具
- 123 个技能按档案（core/web/full-skills）控制暴露面，规避 Codex 技能描述截断
- 一个 curl 安装脚本完成安装，含 Serena、Headroom、codeburn 三款伴随工具的可选勾选

## 适用场景

- 为 Codex CLI 一键配置多 agent 协作与技能工作流
- 让编排器自动把编码任务委派给 planner/debugger/security-reviewer 等专家 agent
- 通过 MCP 接入符号级代码检索、上下文压缩与联网文档查询

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: **All-in-one agent harness for Codex CLI.**
> L92: Boss is the meta-orchestrator at the core of my-codex. It never writes code — it discovers, classifies, matches, de

## 星数曲线

```mermaid
xychart-beta
    title "sehoon787/my-codex 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-26"]
    y-axis "stars" 30 --> 33
    line [31, 32, 31, 32, 32]
```

2026-11-27 31 → 2026-12-26 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `17700f871f2f` · [字段定义](../../DATASET.md)*
