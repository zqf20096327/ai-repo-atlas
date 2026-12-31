# suwubee/browserbot

⭐ 4 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/suwubee/browserbot) · 个人维护 · 中文 README

**Chrome/Edge 浏览器自动化插件：录制回放、AI 流程与 MCP 服务**

面向 Chrome 与 Edge 的浏览器自动化扩展，包含三部分：录制器（点击一遍任务即生成可回放流程，支持参数化与取值提取）、AI 流程（用自然语言描述任务生成可编辑步骤，使用自己的 API key 调用 Claude/OpenAI 或兼容网关）、MCP 服务器（通过本地桥接服务供 Claude Code/Cursor/Codex/VS Code 等工具驱动浏览器，并可将 AI 操作存为可复用流程）。另提供网页抓取（CSV/JSON、网络响应、SSE/WebSocket）、定时任务、HTTP API 与 Python 客户端。安装方式为 Releases 下载 zip 后以开发者模式加载；本地桥接服务可选，需 Go 1.22+ 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 录制一次操作生成可参数化回放流程，支持单标签/多标签/整浏览器运行
- MCP 服务器让 AI 编码工具驱动已登录浏览器，并保存为可复用流程
- 系统级输入发送真实 OS 事件（CGEvent/SendInput/XTEST），页面看到 isTrusted=true
- 抓取列表到 CSV/JSON，监听网络响应与 SSE/WebSocket 消息

## 适用场景

- 把重复的网页操作录制成流程定时自动执行
- 让 Claude Code 或 Cursor 通过 MCP 操控我已登录的浏览器
- 抓取网页列表数据导出 CSV 或 JSON
- 录制 RPA 流程时将变化值设为运行时参数

## 场景标签

`浏览器自动化` `网页抓取` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: - **Record and replay.** Click through a task once. Pause, undo a step, pick text to extract, turn typed values into
> L10: - **MCP server for AI coding tools.** Works with Claude Code, Codex, Cursor, VS Code and Claude Desktop. The AI can
> L15: - **AI flows.** Describe a task and get editable steps. Claude, OpenAI and compatible gateways, with your own API k

## 星数曲线

```mermaid
xychart-beta
    title "suwubee/browserbot 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ec153cb51018` · [字段定义](../../DATASET.md)*
