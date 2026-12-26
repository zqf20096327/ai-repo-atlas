# ziui1008/agent-edge-bridge

⭐ 11 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ziui1008/agent-edge-bridge) · 个人维护 · 中文 README

**让多个 AI Agent 共用本地已登录 Edge/Chrome 的 MCP 桥**

零第三方依赖的本地浏览器控制桥，由纯 Node.js 桥进程、MV3 扩展、Stdio MCP Server 与 edge-ctl CLI 组成，供多个并发 Agent 通过标签页独占租约安全共用同一个已登录浏览器窗口。提供标签页管理、DOM 读取与快照、点击/填表/截图/PDF、网络与控制台抓包、静默音频捕获等 9 类 MCP 工具；默认仅监听回环地址，支持可选 Token 鉴权。需 Node.js 18+ 与手动加载解包扩展。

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

- 零外部依赖，纯 Node.js 标准库实现（node >= 18，无需 npm install）
- 标签页独占租约与按 tabId 写串行队列，支持多 Agent 并发
- 双通道架构：零黄条轻量通道与完整 CDP 通道（chrome.debugger）
- 9 类 MCP 工具：标签页、读取、执行、操作、截图/PDF、抓包、音频捕获等

## 适用场景

- 让 Claude Code / Cursor 等 MCP 客户端操作我已登录的浏览器标签页
- 多个 Agent 并发自动化同一个浏览器窗口且互不冲突
- 静默抓取网页音频并落盘到本地目录

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Zero-dependency local browser bridge** (Pure Node.js 18+ + Chromium/Edge MV3 Extension + Stdio MCP Server + `edge-
> L70: 3. Register the Stdio MCP Server in your agent config (see `mcp-config.example.json`):
> L125: **零第三方依赖的本地浏览器控制桥**（纯 Node.js 18+ + Edge/Chromium MV3 扩展 + Stdio MCP Server + `edge-ctl` CLI），支持**多个并发 Agent 安全共用同

## 星数曲线

```mermaid
xychart-beta
    title "ziui1008/agent-edge-bridge 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-26"]
    y-axis "stars" 6 --> 12
    line [7, 9, 10, 11, 11]
```

2026-12-13 7 → 2026-12-26 11（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `94f71fb5071b` · [字段定义](../../DATASET.md)*
