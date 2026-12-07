# e2e-inc/scout

⭐ 73 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/e2e-inc/scout) · 组织维护

**为 AI agent 设计的 OpenAPI 驱动 API 测试 CLI**

scout 是一个面向 AI agent 的 API 测试命令行工具：解析 OpenAPI 规范、执行带插桩的请求、记录结构化 findings 与覆盖率报告。内置主机锁定、默认禁止写操作、限速与请求预算、凭据脱敏等护栏，也支持无规范模式的 base URL 初始化。通过 `agent init` 安装打包的 agent skill，供 agent 在部署前测试 API；提供 `report --ci` 作为 CI 门禁，fuzz 产生的候选 findings 需人工确认后才能作为门禁依据。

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

- 解析 OpenAPI 规范，执行请求并生成 findings 与覆盖率报告
- 主机锁定、默认封禁写操作、限速/预算/凭据脱敏等护栏
- 提供 agent skill 安装命令与无规范模式
- 支持 CI 门禁、请求链变量捕获与多身份认证配置

## 适用场景

- 让 AI agent 在部署前对我的 API 做真实用户流测试
- 将 API 测试覆盖率与 findings 作为 CI 门禁
- 对 API 做只读基线测试与请求体负向 fuzz

## 场景标签

 · 领域:开发者工具/API 测试

## 证据(README 行号)

> L8: Scout is an OpenAPI-driven API testing CLI built for AI agents. It parses your spec, executes instrumented requests,
> L27: `agent init` copies the version-matched Scout skill to `.agents/skills/scout/` and adds a discovery note to `AGENTS

## 星数曲线

```mermaid
xychart-beta
    title "e2e-inc/scout 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-18", "2026-12-07"]
    y-axis "stars" 69 --> 74
    line [70, 71, 72, 73, 73]
```

2026-11-10 70 → 2026-12-07 73（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6e60b82135e8` · [字段定义](../../DATASET.md)*
