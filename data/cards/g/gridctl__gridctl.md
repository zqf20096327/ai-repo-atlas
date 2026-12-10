# gridctl/gridctl

⭐ 47 · Go · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/gridctl/gridctl) · 个人维护

**把 MCP 服务器栈声明为文件并通过单一网关运行的工具**

Gridctl 用 YAML 声明一组 MCP 服务器，启动后经统一网关暴露工具，并维护 Agent Skills 与 agent 定义注册表；通过 projection 将技能、规则和网关接线写入所选客户端，支持 lockfile 追踪与 git pack 导入。提供 Stack as Code 校验/plan/漂移检测、生成的 Python 容器、hardened 执行模式、用量观测（gridctl optimize）与输出格式转换（JSON/TOON/CSV）。它不运行 agent 的规划或模型循环；运行需要 Docker 或 Podman。安装方式包括安装脚本、Homebrew、预编译二进制与源码构建。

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

- YAML 声明 MCP 服务器栈，apply/status/destroy 生命周期管理
- gridctl link/import 自动检测并接入 17 种客户端
- gridctl optimize 输出用量发现与 token 影响估算
- output_format 支持 TOON/CSV 转换以降低 token 消耗

## 适用场景

- 把团队共享的 MCP 服务器配置纳入版本控制
- 为多个 LLM 客户端统一注入网关与技能配置
- 大规模工具栈下做白名单、分组与调用策略控制

## 场景标签

 · 领域:AI 基础设施/MCP 工具链

## 证据(README 行号)

> L18: Gridctl defines a stack of MCP servers in YAML, starts them, and exposes them through one gateway. Alongside the ga
> L34: Gridctl does not run the agent's planning or model loop. Use an agent runtime of your choice over the gateway, and 
> L112: Supported clients: Claude Desktop, Claude Code, Cursor, Windsurf, VS Code, Gemini, Antigravity, OpenCode, Grok Bui

## 星数曲线

```mermaid
xychart-beta
    title "gridctl/gridctl 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-15", "2026-12-02", "2026-12-06", "2026-12-10"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 47, 47]
```

2026-11-11 46 → 2026-12-10 47（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `a3ab3731bb91` · [字段定义](../../DATASET.md)*
