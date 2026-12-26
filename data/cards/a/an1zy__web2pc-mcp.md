# an1zy/web2pc-mcp

⭐ 9 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/an1zy/web2pc-mcp) · 个人维护 · 中文 README

**把本地文件/shell/MCP 工具经隧道暴露给网页 AI 聊天的桥接服务器**

单个 Python 包提供本地 Streamable HTTP MCP 服务器与桌面审批控制台：内置 14 个跨平台 PC 工具（读写文件、shell、剪贴板等），并把本地 stdio MCP 服务器代理为远程工具；所有写入、编辑、删除与 shell 调用在 localhost 审批 HUD 暂停，支持 Y/S/N 决策、diff 预览、倒计时自动拒绝与一键 Kill-Switch。内置 localhost.run/ngrok/cloudflared/tailscale 四种 HTTPS 隧道管理，API key 鉴权，仅 localhost 提供 HUD，默认超时拒绝。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 MCP 服务器 + 审批 HUD + Kill-Switch 的单包方案
- 14 个跨平台内置工具与 stdio MCP 服务器远程代理
- 内置 4 种隧道（localhost.run/ngrok/cloudflared/tailscale）并带进程守护
- 默认拒绝（fail closed）安全模型与同源浏览器防护

## 适用场景

- 在 Claude.ai/ChatGPT 网页端安全调用本机文件与 shell
- 把已有本地 stdio MCP 服务器接入远程网页客户端
- 需要人工逐条审批 AI 写操作与命令执行的工作流

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L15: Local Streamable HTTP MCP server and desktop approval console in a single Python package (zero frontend build step,
> L23: - **Stdio to Remote MCP Proxy (`proxy.py`)**: Reads standard `mcp_config.json` (`mcpServers` or VS Code `servers`),

## 星数曲线

```mermaid
xychart-beta
    title "an1zy/web2pc-mcp 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 10
    line [3, 4, 5, 7, 8, 9, 9]
```

2026-12-10 3 → 2026-12-26 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `012c1597dcef` · [字段定义](../../DATASET.md)*
