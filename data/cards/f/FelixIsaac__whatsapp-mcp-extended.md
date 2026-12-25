# FelixIsaac/whatsapp-mcp-extended

⭐ 54 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/FelixIsaac/whatsapp-mcp-extended) · 个人维护

**给 AI 客户端提供 WhatsApp 收发与管理能力的 MCP 服务器**

基于 MCP 的 WhatsApp 服务器，由 Go 桥接（whatsmeow）与 Python MCP 服务组成，另有 Web UI。默认暴露 26 个工具，按 toolset 分组：消息收发/编辑/撤回/反应、媒体下载、联系人搜索、群组管理、在线状态、频道、历史同步；提供带 HMAC 签名与重试的 webhook 系统。通过 stdio/SSE/streamable-http 传输接入 Claude Desktop、Cursor 等客户端。提供 Docker 部署、联系人白名单安全门，README 明确第三方桥接存在封号风险并建议使用非个人号码。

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

- 26 个 MCP 工具按 10 个 toolset 门控，可裁剪为 15 个 lean 工具集
- webhook 支持多触发器、正则匹配、HMAC-SHA256 签名与指数退避重试
- 设计为原始数据传输层，返回原始文件路径与消息数组供 agent 组合
- plugins/ 目录提供语音转写（whisper/mlx-whisper）与语义检索参考插件

## 适用场景

- 让 Claude Desktop/Cursor 直接读写和搜索 WhatsApp 消息
- 通过 webhook 把新消息实时推送到自有服务
- 批量管理群组成员、频道订阅与在线状态
- 给 agent 提供语音消息转写与历史语义检索素材

## 场景标签

`工作流自动化` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L3: An extended Model Context Protocol (MCP) server for WhatsApp with a toolset-gated, agent-facing surface for messagin
> L44: ### Claude Desktop / Cursor Integration
> L162: * **Do One Thing Well:** Be a rock-solid, production-grade transport layer to WhatsApp (socket lifecycle, messagin

## 星数曲线

```mermaid
xychart-beta
    title "FelixIsaac/whatsapp-mcp-extended 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 44 --> 55
    line [45, 46, 47, 49, 51, 52, 53, 54, 54]
```

2026-11-26 45 → 2026-12-25 54（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `95a77b248c2a` · [字段定义](../../DATASET.md)*
