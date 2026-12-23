# administrakt0r/Jules-Google-AI-autonomous-agents

⭐ 21 · Shell · MIT · 推送 2026-11-11 · [GitHub](https://github.com/administrakt0r/Jules-Google-AI-autonomous-agents) · [官网](https://julesai.pages.dev/) · 个人维护

**面向开发者的自主 AI Agent 提示词集合，用于代码库维护**

一组可复制粘贴到 Agent 平台的专用提示词，覆盖 28 个专业方向（安全、性能、测试、文档、CI/CD、容器、Kubernetes 等）。每个提示词遵循统一的生命周期结构（ORIENT→DISCOVER→ADAPT→…→DOCUMENT），要求 Agent 先检查 Git 状态、探测仓库实际技术栈，再按探测结果适配执行，无法探测的专业保持 no-op。仓库自带 validate_agents.sh 与 GitHub Actions 工作流校验提示词合规性。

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

- 28 个专业方向的 Agent 提示词，覆盖安全/性能/测试/DevOps 等领域
- 统一九阶段生命周期契约，跨 Agent 边界由 JULES.md 约束
- 提供 validate_agents.sh 与 CI 工作流校验所有根提示词
- 栈无关设计，不假定特定包管理器或构建命令

## 适用场景

- 把特定专业方向的 Agent 提示词复制到 Jules 等 Agent 平台优化代码库
- 按仓库探测到的技术栈选择对应专家提示词
- 参考其 Agent 架构文档设计自己的多 Agent 协作规范

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Portable, specialized AI-agent prompts for arbitrary codebases. Each prompt separates **Specialist Policy → Reposito
> L48: Copy an individual prompt into an agent platform. It is intentionally stack-agnostic and should be used in the targ

## 星数曲线

```mermaid
xychart-beta
    title "administrakt0r/Jules-Google-AI-autonomous-agents 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-24 21 → 2026-12-23 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `265d2579490f` · [字段定义](../../DATASET.md)*
