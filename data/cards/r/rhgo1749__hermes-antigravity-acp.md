# rhgo1749/hermes-antigravity-acp

⭐ 20 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/rhgo1749/hermes-antigravity-acp) · 个人维护

**将 Google 官方 Antigravity ACP 服务器接入 Hermes Agent 的模型提供插件**

该插件通过标准 ACP v1 JSON-RPC over stdio，把 Google 官方 Antigravity ACP 服务器作为 Hermes Agent 的模型提供方，无需补丁 Hermes Core 或重写私有传输。默认 Parked-MCP 引擎将工具执行保留在 Hermes 侧并维护 ACP 会话，Replay 引擎可显式启用。提供跨平台安装器：从 dl.google.com 下载发布者固定的官方服务器，提取前做 SHA-256 校验，支持独立安装与 Hermes 插件目录两条路径。声明为独立项目，不隶属 Google，不再分发其专有二进制或复制 OAuth 凭据。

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

- 通过 ACP v1 JSON-RPC over stdio 接入官方 Antigravity 服务器，无需 Hermes Core 补丁
- 默认 Parked-MCP 引擎：工具执行停驻于 Hermes，保留官方 ACP 会话；Replay 引擎显式启用
- 模型发现基于服务器实时通告的 ID，无内置猜测清单；会话连续性覆盖委托子会话
- 跨平台安装器：发布者固定下载、SHA-256 校验、明确生命周期管理、无自更新

## 适用场景

- 在 Hermes Agent 中通过官方 Antigravity 服务器使用模型
- 希望工具调用在 Hermes 本地执行并保持 ACP 会话连续
- 需要在 Linux/macOS/Windows 上以固定版本管理官方服务器安装与卸载

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Use Google's **official Antigravity ACP server** as a model provider for
> L12: The default **Parked-MCP** engine keeps tool execution in Hermes while
> L133: ### Engines: Parked-MCP (default) and Replay (selectable)

## 星数曲线

```mermaid
xychart-beta
    title "rhgo1749/hermes-antigravity-acp 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 3 --> 21
    line [4, 5, 8, 9, 10, 13, 16, 15, 16, 17, 18, 20]
```

2026-12-02 4 → 2026-12-21 20（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `434922099678` · [字段定义](../../DATASET.md)*
