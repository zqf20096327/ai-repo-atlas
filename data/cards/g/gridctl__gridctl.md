# gridctl/gridctl

⭐ 47 · Go · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/gridctl/gridctl) · 组织维护

**给开发者用版本管理文件声明并统一网关化 MCP 服务器的工具**

Gridctl 用 YAML 定义 MCP 服务器栈，启动它们并通过单一网关暴露；同时维护技能库与 agent 定义的注册表，并将这些资源、agents.md 全局规则与网关接线投射到所选客户端，用锁文件跟踪归属。支持栈校验、部署变更预览与漂移检测、生成式 Python 容器构建（非 root、锁定基础镜像）、硬化执行模式、用量观测与 optimize 建议输出，以及 JSON/TOON/CSV 输出格式转换与工具面白名单控制。不运行 agent 的规划或模型循环，需自行选择 agent 运行时。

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

- 单一网关统一运行 YAML 声明的 MCP 服务器栈
- 将技能、agent 定义与规则投射到多个客户端并锁文件跟踪
- 支持硬化容器执行模式、漂移检测与用量观测/optimize
- 输出格式转换（TOON/CSV）降低 token 消耗

## 适用场景

- 把团队的 MCP 服务器与 agent 配置放进 git 版本管理
- 一台机器上集中运行多个 MCP 服务器并接入多个 LLM 客户端
- 审计与优化 agent 工具调用的用量与 token 开销

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: Gridctl defines a stack of MCP servers in YAML, starts them, and exposes them through one gateway. Alongside the ga
> L34: Gridctl does not run the agent's planning or model loop. Use an agent runtime of your choice over the gateway, and 

## 星数曲线

```mermaid
xychart-beta
    title "gridctl/gridctl 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-15", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 44 --> 49
    line [45, 46, 47, 48, 47, 47]
```

2026-11-07 45 → 2026-12-07 47（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `c2968fc13b34` · [字段定义](../../DATASET.md)*
