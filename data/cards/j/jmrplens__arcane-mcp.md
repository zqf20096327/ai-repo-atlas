# jmrplens/arcane-mcp

⭐ 3 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/jmrplens/arcane-mcp) · [官网](https://docs.jmrp.io/arcane-mcp/) · 个人维护

**为 MCP 客户端封装 Arcane Docker 管理 API 的服务器**

将 Docker 管理平台 Arcane 的 API 操作映射为 551 个目录动作、55 个域，通过三种 MCP 工具表面（dynamic/meta/individual）暴露，支持 stdio 与 HTTP 两种传输。面向使用 Claude、Cursor、VS Code 等 MCP 客户端的自托管用户，用自然语言执行容器、镜像、Compose、网络、Swarm、Podman 等管理操作。破坏性操作需 confirm:true 保护的机制；独立社区项目，与 Arcane 官方无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 551 个动作覆盖 Arcane API（v3.5.1 共 557 个操作），CI 强制对齐
- 三种工具表面：dynamic 2 个工具约 900 token，meta 55 个，individual 551 个
- 破坏性操作需 confirm:true，支持只读模式与安全模式（仅预览）
- 单一自包含二进制，支持 stdio 与 HTTP（/mcp）传输

## 适用场景

- 通过对话查询和管理 NAS/服务器上的 Docker 容器
- 拉取镜像并重新部署 Compose 项目
- 为自托管环境提供多用户的共享 HTTP MCP 服务

## 场景标签

 · 领域:开发者工具/基础设施管理

## 证据(README 行号)

> L3: # Arcane MCP Server
> L11: **All of Arcane for your AI assistant.** Every capability of the Docker management platform's API, as 551 actions i
> L23: - **Three tool surfaces.** `dynamic`, the default: 2 tools, ~900 tokens of context. `meta`: 55 tools, ~41 k tokens.


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a1b295ae771c` · [字段定义](../../DATASET.md)*
