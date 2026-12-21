# ry-ops/unifi-mcp-server

⭐ 19 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ry-ops/unifi-mcp-server) · [官网](https://ry-ops.github.io/unifi-mcp-server/) · 个人维护

**面向 Claude 等 MCP 客户端的 UniFi 网络管理服务器**

将 UniFi Network API v11.0.97 的全部 73 个操作封装为 87 个 MCP 工具（另含 9 个 Site Manager 工具与 4 个提示 playbook），所有请求经 api.ui.com 云连接器到达本地控制台，无需 VPN 或控制台 IP。每个工具标注只读/写入/破坏性，支持 UNIFI_READ_ONLY=true 仅注册只读工具；工具代码由 OpenAPI spec 自动生成，提供 Claude Code 与 Claude Desktop 接入配置。MIT 许可，fork 自 zcking/mcp-server-unifi。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 UniFi Network API 全部 73 个操作，共 87 个 MCP 工具
- 经 api.ui.com 云连接器远程访问，无需 VPN 与控制台 IP
- 工具按只读/写入/破坏性标注，UNIFI_READ_ONLY 可关闭全部写操作
- 工具代码从 OpenAPI spec 生成并配有离线测试

## 适用场景

- 用自然语言查询网络设备与客户端在线状态
- 通过对话生成访客 Wi-Fi 券或调整防火墙策略
- 远程重启接入点或对交换机端口做 PoE 断电
- 在只读模式下让 AI 检查站点健康与 ISP 延迟

## 场景标签

 · 领域:网络管理/基础设施运维

## 证据(README 行号)

> L11:  Ask your UniFi network anything. An MCP server that gives Claude, or any MCP client, the whole UniFi Network API, 
> L24: - 🌐 **Covers the whole Network API.** One tool for each of the 73 operations in the UniFi Network API v11.0.97: dev
> L87: **5. Connect your MCP client.** For Claude Code:

## 星数曲线

```mermaid
xychart-beta
    title "ry-ops/unifi-mcp-server 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 19]
```

2026-11-30 15 → 2026-12-21 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e16745f12611` · [字段定义](../../DATASET.md)*
