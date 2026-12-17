# gemron/Termexo

⭐ 128 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 个人维护 · 中文 README

**本地优先的 AI coding agent 管理工作台：让 AI 通过 MCP 操作其他 agent 终端**

基于 Tauri 2 + Angular 的桌面应用（Windows/macOS/Linux），将 Claude Code、Codex CLI、OpenCode、Pi Agent、Grok Build、Antigravity 六类 coding agent 的真实终端汇聚在同一工作台中：通过本地 MCP 服务器让一个 AI 查找其他 agent 的终端、发送提示、提交并读取回复；提供工作区组织、任务板、浮动 HUD 状态提醒、原生会话恢复与交接包。远程访问需自建 relay 或可信 LAN/VPN，默认关闭；MCP 默认关闭且仅限主机使用。模型订阅需自行配置，产品本身不含。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 MCP 服务器：让接入的 AI 操作六个 agent 终端（查找/发送/提交/读回复）
- 浮动 HUD 显示运行中的 agent、token 用量与等待批准通知
- 工作区、任务板与状态提醒，支持原生会话搜索恢复与交接包
- 自托管 relay/LAN/VPN 实现手机续连，AES-256-GCM 加密会话

## 适用场景

- 同时运行多个 coding agent 时在一个界面跟进进度与批准请求
- 让一个 AI 代为向 Claude Code/Codex 等终端下发指令并读取结果
- 离开工位后从手机回复批准请求或继续任务
- 按项目分组管理终端、布局与模型配置

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L34: **Use MCP to let AI operate Claude Code, Codex, OpenCode, Pi Agent, Grok Build, and Antigravity terminals.**
> L60: With several AI coding tools running, you spend time sending requests, checking progress, and copying replies betwe
> L75: **Available today and planned:** These scenarios center on individuals and team members operating their own workben

## 星数曲线

```mermaid
xychart-beta
    title "gemron/Termexo 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 48 --> 135
    line [55, 56, 58, 59, 61, 116, 123, 124, 125, 127, 128, 127, 128, 128]
```

2026-11-18 55 → 2026-12-17 128（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `69d3d6e7f763` · [字段定义](../../DATASET.md)*
