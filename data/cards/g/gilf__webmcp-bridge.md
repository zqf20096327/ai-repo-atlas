# gilf/webmcp-bridge

⭐ 4 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/gilf/webmcp-bridge) · 个人维护

**让 Web 应用安全向 AI agent 暴露 WebMCP 工具的库**

零依赖的 TypeScript ESM 库，用于在浏览器中注册与执行 WebMCP 工具。执行管线包含递归 JSON Schema 校验与净化、按 read/mutate_low/mutate_high 分级的人工确认门槛、AbortSignal 生命周期绑定与自动清理、并发策略控制（parallel/serial/drop/abort-previous）、中间件链与结构化审计日志。附带测试与 mock harness，可在无 WebMCP 浏览器环境下运行测试；提供 React/Angular/Vue/Lit 可选适配器子路径导出。要求 ESM 包与现代浏览器，Node.js >=20。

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

- 递归 JSON Schema 校验、必填检查与未声明键剥离
- 按风险分级的高危操作人工确认（HITL）机制
- AbortSignal 生命周期绑定、并发策略与结构化审计日志
- 内置 testing 子包提供 createTestBridge 与 mock model context

## 适用场景

- Web 应用向浏览器 AI agent 注册带校验的工具
- 高危操作（如结账、写入）执行前需用户确认的场景
- 在不支持 WebMCP 的环境或 SSR 中安全降级运行
- 为 agent 工具编写隔离的单元/集成测试

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: A zero-dependency TypeScript ESM library for safely registering and executing browser **WebMCP** (`document.modelCon

## 星数曲线

```mermaid
xychart-beta
    title "gilf/webmcp-bridge 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-18 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `352d6af756d2` · [字段定义](../../DATASET.md)*
