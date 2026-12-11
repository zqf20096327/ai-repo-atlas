# AbdurrehmanSubhani/whatsapp-agents-mcp

⭐ 4 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/AbdurrehmanSubhani/whatsapp-agents-mcp) · [官网](https://www.npmjs.com/package/whatsapp-agents-mcp) · 个人维护

**把任意 AI agent 接入 WhatsApp 收发消息与媒体的 MCP 服务器**

一个开源 MCP 服务器，基于 WhatsApp Agent Platform 官方 API，让 MCP 兼容的 agent 能向用户发送文本、媒体文件、请求审批并接收回复。支持 stdio 与 Streamable HTTP 两种传输，兼容当前与旧版 MCP 规范。提供 npx 一键安装向导，可自动注册到 25 个 agent 客户端，API key 存入系统密钥链。接收消息采用 long-poll 机制（平台无 webhook），Claude Code 支持推送模式。含发送方白名单、沙箱文件访问、本地回环限制与 bearer 认证等安全设置。需 Node.js 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- stdio + Streamable HTTP 双传输，兼容新旧 MCP 规范
- npx 一键向导注册到 25 个 agent 客户端，API key 存 OS 密钥链
- 基于官方 WhatsApp Agent Platform API，无网页抓取
- 6 个带类型化 schema 的工具：收消息/发文本/发媒体/标记已读/下载/删除媒体

## 适用场景

- 长任务完成后通过 WhatsApp 接收通知与结果
- 在手机上回复指令批准 agent 执行风险操作
- 从手机发送文件或截图让 agent 继续处理
- CI 或脚本环境中自动配置 agent 的 WhatsApp 通道

## 场景标签

 · 领域:AI 基础设施/agent 通信

## 证据(README 行号)

> L5: **Connect any AI agent to WhatsApp.** An open-source MCP server that
> L33: agent a real WhatsApp line, built on the official **WhatsApp Agent Platform** API: no web-scraping and no
> L40: - **Any client, every transport:** stdio and Streamable HTTP, each serving clients on the current

## 星数曲线

```mermaid
xychart-beta
    title "AbdurrehmanSubhani/whatsapp-agents-mcp 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-10 4 → 2026-12-11 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `405702aef650` · [字段定义](../../DATASET.md)*
