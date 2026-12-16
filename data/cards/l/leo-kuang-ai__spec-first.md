# leo-kuang-ai/spec-first

⭐ 117 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/leo-kuang-ai/spec-first) · [官网](http://spec-first.cn/) · 组织维护 · 中文 README

**研发团队的 AI Coding 工作流框架：留存意图、证据与交接**

以 npm CLI 分发的 AI Coding Harness，围绕 Intent→Spec→Plan→Tasks→Code→Review→Knowledge 提供一组 spec-* workflow 入口，由 Claude Code、Codex 等宿主在会话中调用。产物（需求、计划、验证证据、经验）以文件形式留在项目 docs/ 目录内，跨会话与跨宿主可接续。机制上区分宿主（模型与执行）、本工具（连接与边界）、项目 owner（授权与验收），交付到 PR 需显式授权。需 Node.js ≥20、Git 与至少一个受支持的宿主 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- spec-ideate/spec-plan/spec-work/spec-debug 等研发主流程入口链
- 完成声明附带真实命令、exit code、日志等验证证据
- 支持 Claude Code、Codex、Kiro、Cursor 等多宿主初始化
- 经验沉淀到 docs/solutions/ 并带来源与失效条件

## 适用场景

- 团队已用 AI coding 宿主，需要跨会话保留意图与交接
- 需要把需求、计划、review 和验证证据留存到仓库
- 把验证过的解法沉淀为可复用的项目知识

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: `spec-first` 是留在仓库里的 AI Coding Harness，把 AI coding 会话变成可信、由项目拥有的变更。它把需求、计划、执行、评审和证据连成一条闭环，下一次会话、评审者和同事可以直接接上。当前定位是 A
> L53: 需要 Node.js `>=20.0.0`、npm、Git，以及至少一个受支持的 AI coding 宿主。前两步在终端完成，后两步在宿主会话中完成。

## 星数曲线

```mermaid
xychart-beta
    title "leo-kuang-ai/spec-first 星数(近 10 点)"
    x-axis ["2026-11-17", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-16"]
    y-axis "stars" 110 --> 118
    line [111, 114, 113, 114, 115, 114, 115, 116, 117, 117]
```

2026-11-17 111 → 2026-12-16 117（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `2cf0b58a9478` · [字段定义](../../DATASET.md)*
