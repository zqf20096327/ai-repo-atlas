# rhgo1749/hermes-antigravity-acp

⭐ 33 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/rhgo1749/hermes-antigravity-acp) · 个人维护

**Hermes Agent 接入 Google Antigravity ACP 服务器的模型提供插件**

通过标准 ACP v1 JSON-RPC over stdio，将 Google 官方 Antigravity ACP 服务器作为 Hermes Agent 的模型提供方，无需补丁 Hermes Core 或 TUI 抓取。默认 Parked-MCP 引擎在 Hermes 内执行工具调用并保留官方 ACP 会话，可选 Replay 引擎。提供 git clone 加安装脚本的跨平台安装路径与 Hermes 插件目录安装路径。声明独立项目，不分发 Google 二进制，不处理 OAuth 凭据；认证与首次模型调用不在快速开始范围内。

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

- 通过 ACP v1 JSON-RPC over stdio 连接 Google 官方 Antigravity ACP 服务器
- 默认 Parked-MCP 引擎：工具在 Hermes 内执行并保留官方会话，可选 Replay 引擎
- 服务器宣告的模型 ID 实时发现，不内置模型清单
- 带 publisher SHA-256 校验的显式安装与生命周期管理

## 适用场景

- 让 Hermes Agent 使用 Antigravity ACP 服务器提供的模型
- 在会话内切换模型并按 effort 分组折叠选择项
- 为多个隔离会话管理 ACP 连接与闲置参数

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Use Google's **official Antigravity ACP server** as a model provider for
> L12: The default **Parked-MCP** engine keeps tool execution in Hermes while
> L59: Start or reload Hermes and select **Antigravity ACP** in its provider/model

## 星数曲线

```mermaid
xychart-beta
    title "rhgo1749/hermes-antigravity-acp 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 34
    line [5, 8, 9, 10, 13, 16, 15, 16, 17, 18, 20, 21, 22, 23, 24, 25, 27, 29, 31, 32, 32]
```

2026-12-04 5 → 2027-01-02 32（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0b47bd3300d8` · [字段定义](../../DATASET.md)*
