# damnitjoshua/dia-mcp

⭐ 3 · Python · MIT · 推送 2026-11-05 · [GitHub](https://github.com/damnitjoshua/dia-mcp) · 个人维护

**让 AI agent 通过 MCP 控制已打开的 Dia 浏览器**

一个面向 Dia 浏览器的 MCP server：通过浏览器扩展与本地 bridge（127.0.0.1:9777）暴露活动标签页的 Chrome DevTools Protocol，使 Claude Desktop、Cursor、Hermes、VS Code 等 MCP 客户端可读取页面、点击、输入、检查网络请求与控制台错误、截图。工具名与参数对齐 chrome-devtools-mcp，无需 debug 端口或重启浏览器。限制：仅支持 macOS，Dia 需 1.56 以上版本且一次只能附加一个标签页，Lighthouse/性能追踪等工具不可用。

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

- 通过 chrome.debugger 扩展通道附加已运行的 Dia，无需 --remote-debugging-port 与重启
- 约 30 个工具覆盖页面导航、交互、网络/控制台检查、模拟与截图
- 工具名与参数对齐 chrome-devtools-mcp，可复用既有提示词
- 附带 18 项 selftest、15 项离线服务器测试与 20 项 parity 检查

## 适用场景

- 让 agent 操作我已登录的 Dia 会话完成网页任务
- agent 读取页面的网络请求和控制台错误做调试
- 为写好的 chrome-devtools-mcp 提示词复用到 Dia 上

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: `dia-mcp` is the Dia equivalent of `chrome-devtools-mcp`. It exposes the Chrome DevTools
> L15: your agent  →  mcp_server.py  →  bridge.py (127.0.0.1:9777)  →  Dia extension  →  chrome.debugger  →  your tab
> L267: Yes. It is a plain stdio MCP server, so any client that speaks MCP can run it.

## 星数曲线

```mermaid
xychart-beta
    title "damnitjoshua/dia-mcp 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `b96fca2d3556` · [字段定义](../../DATASET.md)*
