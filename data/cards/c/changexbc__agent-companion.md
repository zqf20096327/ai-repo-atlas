# changexbc/agent-companion

⭐ 10 · Rust · MIT · 推送 2026-10-03 · [GitHub](https://github.com/changexbc/agent-companion) · [官网](https://changexbc.github.io/agent-companion/) · 个人维护 · 中文 README

**给多 Agent 用户集中显示会话状态的桌面悬浮栏**

Rust/Tauri 桌面悬浮栏应用，通过接入 Codex、WorkBuddy、CodeBuddy、Codeg 四类客户端的 Hooks/Webhook，集中展示各 Agent 会话的运行中、待确认、已完成状态，支持悬停查看详情、确认提示卡与点击跳回原会话。提供 macOS/Windows/Linux 安装包、应用内签名更新与更新代理配置，打包后无需 Node.js 或 Python；本产品自身不产出 AI 输出，接入依赖对应客户端安装 Hook。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 Hooks/Webhook 汇聚四个 Agent 来源的状态并区分会话来源
- 待确认/完成时弹出提示卡，可点击跳回原会话
- Rust 本地服务接收事件，打包后无需 Node.js 或 Python
- 应用内更新带签名校验，可配置 HTTP/HTTPS 更新代理

## 适用场景

- 同时跑多个 Agent 时在桌面一眼掌握谁在运行、谁待确认
- 不反复切换窗口即可发现需要人工确认的权限请求
- 任务完成时通过桌面卡片获得提醒并跳回原会话

## 场景标签

 · 领域:开发者工具/Agent 状态监控

## 证据(README 行号)

> L7: Agent Companion 是一款桌面悬浮会话助手。把 Codex、WorkBuddy、CodeBuddy 和 Codeg 的任务状态集中到一条悬浮栏里：看一眼就知道谁还在工作、谁需要你确认，点击即可回到支持跳转的原会话。
> L44: 2. **接入 Agent**：从托盘进入设置，选择需要监听的 Codex、WorkBuddy、CodeBuddy 或 Codeg。接入依赖对应客户端的 Hooks / Webhook。
> L62: |原生监控|Rust 本地服务接收 Hooks / Webhook；打包后的应用无需 Node.js 或 Python|

## 星数曲线

```mermaid
xychart-beta
    title "changexbc/agent-companion 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 7 --> 11
    line [8, 10, 10]
```

2026-10-18 8 → 2027-01-02 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `69e08e35a895` · [字段定义](../../DATASET.md)*
