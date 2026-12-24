# guided-engineering/OpenPrompt-Specification

⭐ 28 · JavaScript · MIT · 推送 2026-11-13 · [GitHub](https://github.com/guided-engineering/OpenPrompt-Specification) · 组织维护

**用结构化提示与证据链管理编码 agent 软件开发流程的规范**

提供一套通过模块化 prompt、Agent Skills 与可复现文档管理软件开发生命周期的规范体系：核心是 OPS prompt 任务契约（目标、约束、步骤、完成判据），配合 ops-author/ops-execute 两个可移植 Skills，经 SKILL.md 安装到已有 agent 宿主；自带依赖无关的 YAML 校验器（ops-validate）、JSON Schema、示例与模板。仓库本身不添加运行时，沿用用户已有的 agent 宿主。曾以 Spec-Driven Development 框架自述，现行契约替换了旧设计。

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

- OPS prompt 任务契约：目标、约束、步骤与完成检查
- ops-validate 单文件校验器，无依赖可独立运行
- 两个可移植 Skills（ops-author/ops-execute）经 skills CLI 安装到 agent 宿主
- 附 JSON Schema、示例、模板与本地研究结果

## 适用场景

- 让编码 agent 以小步验证单元执行任务并留证据
- 为团队制定可校验的 agent 任务契约与工作日志
- 复用已有 agent 宿主而无需新增运行时

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L8: Guided Engineering adds no runtime. It uses the agent host you already have,
> L10: the **OPS prompt** (OpenPrompt Specification), a validated task definition that
> L67: 1. **Install the Skills** in your agent host. With the

## 星数曲线

```mermaid
xychart-beta
    title "guided-engineering/OpenPrompt-Specification 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-25 28 → 2026-12-24 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c4be2dcc9f9f` · [字段定义](../../DATASET.md)*
