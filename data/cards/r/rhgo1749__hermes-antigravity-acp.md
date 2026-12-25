# rhgo1749/hermes-antigravity-acp

⭐ 24 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/rhgo1749/hermes-antigravity-acp) · 个人维护

**让 Hermes Agent 通过 ACP 使用官方 Antigravity 服务器的模型提供插件**

将 Google 官方 Antigravity ACP 服务器接入 Hermes Agent 作为模型 provider 的插件，通过标准 ACP v1 JSON-RPC over stdio 通信。默认 Parked-MCP 引擎将工具执行保留在 Hermes 侧并保持官方 ACP 会话，可选 Replay 引擎；支持服务器广播的实时模型发现、会话延续、按会话隔离，以及通过配置项合并 -low/-medium/-high 等模型档位行。提供 git clone 后脚本安装与 Hermes 插件目录两条安装路径；README 声明 v0.13.6 尚无已发布的端到端认证与推理验证结果，并提示个人 Antigravity OAuth 的第三方使用受 Google 条款限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ACP v1 JSON-RPC over stdio 接入官方 Antigravity 服务器，无需修改 Hermes Core
- Parked-MCP（默认）与 Replay（显式启用）双引擎，模型档位折叠与隔离会话
- 实时模型发现，模型 ID 由服务器广播而非内置清单
- 安装脚本校验发布方 SHA-256，不重分发二进制、不自动更新

## 适用场景

- 在 Hermes Agent 中切换使用 Antigravity 服务器广播的模型
- 需要在 Hermes 侧执行工具同时保持 ACP 官方会话的工作流
- 按配置管理会话超时、预热、限流重试等运行参数

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Use Google's **official Antigravity ACP server** as a model provider for
> L8: Hermes Agent, through standard
> L12: The default **Parked-MCP** engine keeps tool execution in Hermes while

## 星数曲线

```mermaid
xychart-beta
    title "rhgo1749/hermes-antigravity-acp 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 26
    line [4, 5, 8, 9, 10, 13, 16, 15, 16, 17, 18, 20, 21, 22, 23, 24]
```

2026-12-02 4 → 2026-12-25 24（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `627448192364` · [字段定义](../../DATASET.md)*
