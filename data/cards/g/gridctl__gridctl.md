# gridctl/gridctl

⭐ 48 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/gridctl/gridctl) · 组织维护

**AI agent 的 MCP 服务器与技能 IaC 管理网关**

以声明式 YAML（stack.yaml）定义 MCP 服务器、技能与 agent 配置并纳入 Git 管理，通过本地网关统一路由多个 AI 助手的工具调用。关键机制：运行时按策略放行/拦截工具调用、首次接触记录工具定义并在变更时告警或阻止的 Schema Pinning、通过 gridctl link 将网关地址写入 Claude Code/Cursor 等客户端配置。服务器运行时支持本地进程、Docker/Podman 容器、SSH、远程 MCP 与 OpenAPI 服务。限制：策略按工具名匹配而非参数，绕过网关的调用不受策略约束。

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

- stack.yaml 声明式定义 MCP 服务器，plan/apply 工作流类似 Terraform
- 运行时策略按工具名放行或拦截调用，支持 OAuth、身份范围与速率限制
- Schema Pinning 记录工具定义，变更时告警或阻止待审
- skills/agents/hooks/rules 经 Git-backed packs 分发并同步到指定客户端

## 适用场景

- 多个 AI 助手共享同一组 MCP 服务器，免去逐个改配置文件
- 在网关层对助手可调用的工具做访问控制与审计
- 将技能与 agent 配置随代码一起做版本审查与团队分发
- 排查哪些工具消耗最多 token 并查看调用链路

## 场景标签

 · 领域:AI 基础设施/MCP 编排

## 证据(README 行号)

> L5:  Define your MCP servers, skills, and agent configuration in Git. Enforce tool access policies at runtime.
> L104: Your AI assistant decides which tools to call. gridctl checks each call against your configured policies and rate 
> L19: Adding an MCP server to Claude Code, Cursor, and OpenCode usually means editing three configuration files. With gri

## 星数曲线

```mermaid
xychart-beta
    title "gridctl/gridctl 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-12-02", "2026-12-06", "2026-12-16", "2026-12-18"]
    y-axis "stars" 46 --> 49
    line [47, 48, 47, 48, 48]
```

2026-11-19 47 → 2026-12-18 48（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `0b39468f547c` · [字段定义](../../DATASET.md)*
