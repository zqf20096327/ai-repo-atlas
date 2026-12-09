# undreamt-oss/GabbyAI

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/undreamt-oss/GabbyAI) · [官网](https://docs.undreamt.in/gabby/) · 组织维护

**给开发者的 agent 运行时与治理框架：在策略边界内执行任务**

面向开发者的 agent 运行时与治理框架：定义 agent 能力，通过策略控制工具访问，在显式运行边界内执行模型与工具调用，提供人工审批、JWT RBAC、每运行 token 与成本熔断、可选 Docker/Podman 沙箱及可审计追踪。异步优先，附 FastAPI 服务与版本化 HTTP/SSE API，模型、工具、检索、策略引擎可经 Python 接口替换。无状态运行时，会话历史与持久状态由宿主应用持有。当前为 0.1.0b5 预发布版本，公共扩展 API 在 v1.0 前可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 策略约束下的工具权限、审批钩子与 JWT scope RBAC
- 无状态执行：宿主应用持有会话历史与持久状态
- Skills 支持包/注册表工作流，默认要求 Ed25519 发布者签名验证
- Python API 与 FastAPI /v1 端点，附带生成的 TS/Go/Rust 客户端

## 适用场景

- 为 agent 配置工具权限与执行上限并留下审计轨迹
- 需要人工审批与沙箱隔离的 agent 执行环境
- 作为编排框架之外的受治理执行运行时接入宿主应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **An Agent Runtime and Governance Framework**
> L7: Gabby enables developers to define agent capabilities, enforce tool-use policies, and execute model-driven tasks wit
> L22: Gabby is complementary to agent orchestration frameworks such as LangChain, CrewAI, and IBM BeeAI. Those frameworks

## 星数曲线

```mermaid
xychart-beta
    title "undreamt-oss/GabbyAI 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-09"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-03 10 → 2026-12-09 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `be6677e8d0e4` · [字段定义](../../DATASET.md)*
