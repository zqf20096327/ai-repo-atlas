# hooosberg/AgentLimb

⭐ 112 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/hooosberg/AgentLimb) · [官网](https://agentlimb.com/) · 个人维护 · 中文 README

**让 MCP AI 代理操作已登录 Chrome 浏览器的扩展+本地桥**

MIT 开源的 Chrome 扩展与本地 MCP 桥（127.0.0.1 回环），使支持 MCP 的 AI 代理控制用户已登录的 Chrome 标签页与配置文件。复用现有 cookies/会话，支持多标签后台控制（focus 模拟）、多 Profile 路由、17 个工具（含 upload_file、javascript_eval、browser_batch）、网络/控制台捕获与截图。零 npm 运行时依赖、零遥测；需 Node.js >=18 运行本地 host，安装依赖路径避免非 ASCII 字符。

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

- 复用已登录会话/cookies，橙色标签组内后台控制不抢占前台焦点
- 17 个工具：browser_batch、upload_file 静默注入、javascript_eval、read_page diff 等
- 100% 本地回环：无云端中继、无遥测、零 npm 运行时依赖
- 多客户端信任隔离：最多 6 个 MCP host，任务锁防并发抢占

## 适用场景

- 让 Claude Code/Cursor 等 MCP 客户端操作我已登录的网页（如自动化表单与后台任务）
- 在多个 Chrome Profile 间路由代理任务
- 调试浏览器自动化流程的网络请求与控制台输出

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: **AgentLimb is a cross-platform, MIT open-source Chrome extension + local MCP bridge (`127.0.0.1`) that lets MCP-ca
> L23: - **Multi-Profile Routing & 17 Tools**: Route across multiple Chrome profiles with the `browser` parameter, alongsi

## 星数曲线

```mermaid
xychart-beta
    title "hooosberg/AgentLimb 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 94 --> 113
    line [95, 96, 97, 98, 99, 101, 102, 103, 104, 105, 107, 108, 109, 112, 112]
```

2026-12-02 95 → 2027-01-01 112（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `aeba917b5c57` · [字段定义](../../DATASET.md)*
