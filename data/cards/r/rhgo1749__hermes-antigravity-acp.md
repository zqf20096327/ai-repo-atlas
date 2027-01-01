# rhgo1749/hermes-antigravity-acp

⭐ 32 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/rhgo1749/hermes-antigravity-acp) · 个人维护

**让 Hermes Agent 通过官方 Antigravity ACP 服务器接入模型的插件**

为 Hermes Agent 提供模型 provider 的插件：通过 ACP v1 JSON-RPC over stdio 连接 Google 官方 Antigravity ACP 服务器，无需修改 Hermes Core 或私有传输实现。默认 Parked-MCP 引擎将工具执行保留在 Hermes 侧，可选 Replay 引擎；模型列表来自服务器实时通告，会话按对话范围保持连续；跨平台安装器管理官方服务器下载（发布者 SHA-256 校验）。要求 Hermes >=0.21.6、Python 3 与 Git，认证与首次模型调用不在快速开始范围内。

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

- 默认 Parked-MCP 引擎在 Hermes 侧执行工具调用，可选 Replay 引擎
- 模型发现为实时获取服务器通告 ID，不内置猜测清单
- 跨平台安装器支持 --status/--verify/--uninstall 生命周期管理
- 插件设置支持配置文件、环境变量与代码默认值的严格解析优先级

## 适用场景

- 在 Hermes Agent 中将 Antigravity 作为模型 provider 使用
- 按会话隔离管理 ACP 连接与工具执行
- 在 Linux/macOS/Windows 上安装并管理官方 ACP 服务器

## 场景标签

 · 领域:LLM 基础设施/Agent 接入

## 证据(README 行号)

> L7: Use Google's **official Antigravity ACP server** as a model provider for
> L12: The default **Parked-MCP** engine keeps tool execution in Hermes while
> L42: Requires Hermes `>=0.21.6`, Python 3, Git and a supported target.

## 星数曲线

```mermaid
xychart-beta
    title "rhgo1749/hermes-antigravity-acp 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 34
    line [4, 5, 8, 9, 10, 13, 16, 15, 16, 17, 18, 20, 21, 22, 23, 24, 25, 27, 29, 31, 32]
```

2026-12-03 4 → 2027-01-01 32（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c9553de3dae2` · [字段定义](../../DATASET.md)*
