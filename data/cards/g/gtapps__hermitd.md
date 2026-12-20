# gtapps/hermitd

⭐ 88 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**把 Claude Code 变成常驻本地自托管 Agent 的插件**

以 Claude Code 插件形式运行的自托管常驻 Agent：复用用户已有的 Claude 订阅或 API key，在同一会话中提供心跳检查、定时例程、页面监控、持久状态与看门狗恢复；可接入 Discord/Telegram/iMessage 等聊天渠道并支持多用户协作与审批策略；支持自定义提示词、技能、hooks、MCP 服务器，并自带受管浏览器。本地运行需 tmux，Docker 部署需 Docker Compose v2.17+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Claude Code 插件形式运行，无额外封装，沿用原生会话、插件与 evals
- 心跳与例程预检可在模型外运行，安静检查不消耗模型 token
- 接入 Discord、Telegram、iMessage 等渠道，支持多用户权限与审批策略
- 自带受管浏览器，重复查询可保存为可回放的 flow

## 适用场景

- 在个人或团队机器上运行 24 小时在线的编码 Agent
- 通过聊天工具给 Agent 派活并接收结果与进度
- 让 Agent 定时监控页面、CI 或 PR 变化并主动汇报

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: # Always-on Claude Code agent, local, fully customizable.
> L18: **It's Claude Code.** No new harness, no wrapper. Continue the same session in your terminal or the Claude app via 

## 星数曲线

```mermaid
xychart-beta
    title "gtapps/hermitd 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-20"]
    y-axis "stars" 84 --> 89
    line [85, 86, 87, 88, 88]
```

2026-11-21 85 → 2026-12-20 88（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f1515cb2e13c` · [字段定义](../../DATASET.md)*
