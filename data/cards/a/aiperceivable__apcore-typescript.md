# aiperceivable/apcore-typescript

⭐ 17 · TypeScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/aiperceivable/apcore-typescript) · [官网](https://aipartnerup.com/) · 组织维护

**面向 TypeScript 开发者的模式驱动 AI 可感知模块开发框架**

apcore 是一个 TypeScript SDK，用于构建可被 AI 调用的模块：通过 TypeBox 定义输入/输出 schema 做运行时校验，并在执行管线的每个调用点强制执行 ACL、审批门、中间件与审计。提供基于文件的模块注册、YAML 无代码绑定加载、Prometheus 可观测性、系统级自省模块与异步任务管理。近期版本集中修复了 ACL/审批规则中条件不可求值时的安全放行问题。安装方式为 npm install apcore-js；本仓库已不再维护，开发已迁移至 apstack/apcore monorepo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Schema 驱动模块定义与运行时校验（TypeBox）
- 执行管线内置 ACL、审批门、熔断中间件与审计追踪
- system.* 模块支持 AI 双向自省与运行时控制
- JSON/YAML schema 导出与 Prometheus 指标导出

## 适用场景

- 为 AI agent 提供带访问控制的可调用工具模块
- 对高风险调用（如强制 git push）要求人工审批
- 为模块化后端补充调用审计与可观测性

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L27: A governed runtime for agent-callable capabilities — schema, ACL, approval, and audit enforced at every call.
> L29: apcore is an AI-Perceivable module standard that makes every interface naturally perceivable and understandable by 

## 星数曲线

```mermaid
xychart-beta
    title "aiperceivable/apcore-typescript 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-29 17 → 2026-12-28 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f3866e077525` · [字段定义](../../DATASET.md)*
