# gridctl/gridctl

⭐ 52 · Go · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/gridctl/gridctl) · 组织维护

**MCP 服务器与 agent 技能的 IaC 管理网关工具**

以 Infrastructure as Code 方式管理 MCP 服务器与 agent 技能的工具：在 stack.yaml 中声明 MCP 服务器配置，通过 plan/apply 工作流（类似 Terraform）部署，所有助手客户端连接同一网关，修改一次即可生效。网关在转发前按策略检查工具调用，支持按名称允许/阻止工具、速率限制与 schema pinning（工具定义变更时告警或阻断）。技能、agent 定义与指令存于 Git 并同步到选定客户端，支持本地进程、Docker/Podman、SSH、远程 MCP 与 OpenAPI 服务等多种运行时。限制：工具匹配按名称而非参数，绕过网关的调用不受策略约束。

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

- stack.yaml 声明式管理 MCP 服务器，plan/apply 工作流
- 运行时策略按工具名允许/阻止调用，配速率限制
- schema pinning 检测工具定义变更并阻断待审
- Git-backed packs 分发技能、agent、hooks 与规则

## 适用场景

- 多个 AI 助手共享同一套 MCP 服务器配置
- 统一管控助手可调用的工具权限
- 在 Git 中评审 agent 技能与指令的变更

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Infrastructure as Code for AI agents.
> L5:  Define your MCP servers, skills, and agent configuration in Git. Enforce tool access policies at runtime.
> L104: Your AI assistant decides which tools to call. gridctl checks each call against your configured policies and rate 

## 星数曲线

```mermaid
xychart-beta
    title "gridctl/gridctl 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-16", "2026-12-30", "2027-01-01"]
    y-axis "stars" 46 --> 53
    line [48, 47, 48, 52, 52]
```

2026-12-03 48 → 2027-01-01 52（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `278b580dc42a` · [字段定义](../../DATASET.md)*
