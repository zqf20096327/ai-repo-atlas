# rhgo1749/hermes-antigravity-acp

⭐ 25 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/rhgo1749/hermes-antigravity-acp) · 个人维护

**让 Hermes Agent 通过 ACP 接入官方 Antigravity 服务器的模型提供插件**

将 Google 官方 Antigravity ACP 服务器作为 Hermes Agent 的模型提供者接入，通过标准 ACP v1 JSON-RPC over stdio 通信，无需修改 Hermes Core 或 TUI 抓取。默认 Parked-MCP 引擎在 Hermes 内执行工具调用，Replay 引擎可选；模型发现读取服务器通告的 ID。要求 Hermes >=0.21.6、Python 3 与 Git，通过 git clone 加安装脚本或 Hermes 插件目录安装。README 声明本版本无已发布的端到端认证或推理验证结果，且第三方使用个人 Antigravity OAuth 受 Google 条款限制。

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

- 通过标准 ACP v1 JSON-RPC over stdio 接入官方 Antigravity 服务器
- Parked-MCP 默认引擎在 Hermes 内执行工具，Replay 引擎显式可选
- 模型列表来自服务器实时通告，无内置猜测清单
- 跨平台安装器对下载做发布者 SHA-256 校验，不支持自更新

## 适用场景

- 让 Hermes Agent 使用 Antigravity 服务器作为模型后端
- 在会话中切换模型并按思考力度分组选择
- 为多会话场景管理隔离的 ACP 会话

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Use Google's **official Antigravity ACP server** as a model provider for
> L12: The default **Parked-MCP** engine keeps tool execution in Hermes while
> L14: selectable. This is an independent project, not affiliated with Google.

## 星数曲线

```mermaid
xychart-beta
    title "rhgo1749/hermes-antigravity-acp 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 27
    line [4, 5, 8, 9, 10, 13, 16, 15, 16, 17, 18, 20, 21, 22, 23, 24, 25]
```

2026-12-02 4 → 2026-12-26 25（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3febdabbd2fd` · [字段定义](../../DATASET.md)*
