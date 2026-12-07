# gridctl/gridctl

⭐ 47 · Go · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/gridctl/gridctl) · 组织维护

**开发者用的 MCP 网关：以文件声明并统一管理 agent 工具栈**

Gridctl 用 YAML 声明一组 MCP server，启动后经由单一网关暴露工具，同时维护技能与 agent 定义的注册表，并将技能、agents、hooks 与规则投影到所选客户端，带 lockfile 所有权跟踪。不运行 agent 的规划或模型循环，由用户自选运行时接在网关之上。支持 stack-as-code 校验/漂移检测、生成 Python 容器（非 root、固定基镜像）、 hardened 执行模式、用量观测与 optimize 报告、TOON/CSV 输出格式转换以降低 token 消耗，以及工具面白名单/分组/按客户端限制。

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

- YAML 声明 MCP server 栈，单网关统一暴露，支持 validate/plan/漂移检测
- gridctl link/import 自动检测并写入 17 种客户端配置
- hardened 执行模式：非 root 容器、只读根、默认无网络
- optimize 报告与 TOON/CSV 输出转换（表格类数据 25–61% token 节省）

## 适用场景

- 把团队的 MCP 服务器与 agent 定义纳入版本控制统一管理
- 一次将技能、规则与网关配置投影到多个 LLM 客户端
- 审计并优化已运行网关的未用工具与 schema 开销
- 以沙箱化容器运行不受信任的 MCP 服务器

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Gridctl runs MCP servers behind one gateway; separate projection writes skills, agents, hooks, and rules to support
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `1e998a6ade47` · [字段定义](../../DATASET.md)*
