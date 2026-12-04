# gridctl/gridctl

⭐ 48 · Go · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/gridctl/gridctl) · 组织维护

**开发者用 YAML 声明式管理 MCP 网关与 agent 配置的工具**

gridctl 以 YAML 文件声明 MCP 服务器栈，启动后经单一网关暴露工具，并维护 Agent Skills 与 agent 定义的注册表；通过 projection 将技能、agents、hooks 与规则写入受支持的客户端，配合 lockfile 跟踪归属。支持 `gridctl plan` 预览部署变更、漂移检测、导入既有客户端配置，以及用量观测与输出格式转换以降低 token 消耗。自身不运行 agent 的规划或模型循环，需搭配用户自选的 agent 运行时。安装需 Docker 或 Podman。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 声明 MCP 服务器栈，单一网关统一暴露
- Skills/agents/rules 投影到多个 LLM 客户端并 lockfile 跟踪
- gridctl plan 预览变更、后台漂移检测
- 输出格式转换（TOON/CSV）降低 25–61% token 消耗

## 适用场景

- 将团队的 MCP 服务器与 agent 配置纳入版本控制
- 在多个 LLM 客户端间同步技能与规则投影
- 审计 MCP 工具调用用量并优化未用服务器/工具

## 场景标签

 · 领域:AI 开发基础设施/agent 编排

## 证据(README 行号)

> L6:  Gridctl runs MCP servers behind one gateway; separate projection writes skills, agents, hooks, and rules to support
> L18: Gridctl defines a stack of MCP servers in YAML, starts them, and exposes them through one gateway. Alongside the ga
> L34: Gridctl does not run the agent's planning or model loop. Use an agent runtime of your choice over the gateway, and 

## 星数曲线

```mermaid
xychart-beta
    title "gridctl/gridctl 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-15", "2026-12-02", "2026-12-04"]
    y-axis "stars" 44 --> 49
    line [45, 46, 47, 48, 48]
```

2026-11-01 45 → 2026-12-04 48（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `c51e8de6f1cc` · [字段定义](../../DATASET.md)*
