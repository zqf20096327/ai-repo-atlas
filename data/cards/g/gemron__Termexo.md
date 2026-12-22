# gemron/Termexo

⭐ 130 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 组织维护 · 中文 README

**为编码 agent 提供本地终端工作台，可从手机重连**

基于 Tauri 2 与 Angular 22 的本地优先终端工作台，为 Claude Code、Codex CLI、OpenCode、Pi Agent、Grok Build、Antigravity、Kimi Code CLI、Amp CLI 等编码 agent 各提供一个终端标签页，支持会话恢复、handoff 交接、浮动 HUD 提醒、任务板与模型/账户配置。通过本地 MCP 服务器让 AI 操作其他 agent 终端；另提供 Fleet 伴生应用做多机任务路由，以及经自建 relay 或可信 LAN/VPN 的手机远程访问。不含模型订阅，agent CLI 需自行安装配置。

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

- 每个编码 agent 一个终端，支持恢复原生会话与跨 agent handoff
- 本地 MCP 服务器让 AI 查看和操作其他 agent 终端（默认关闭，仅限本机）
- 经自建 relay / 可信 LAN / VPN 从手机重连同一终端，AES-256-GCM 加密
- Termexo Fleet 按任务难度在多机节点间路由任务

## 适用场景

- 同时运行多个编码 agent，分别负责实现、测试与代码审查
- 离开电脑后用手机查看 agent 进度并回复审批请求
- 把一个 agent 的对话连同上下文交给另一个 agent 继续
- 在多台机器间按账号和模型分配任务并跟踪执行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A local terminal workbench for your coding agents.
> L25: Let Claude Code implement a change while Codex reviews the diff beside it. Termexo gives each agent a terminal in y
> L91: 1. Open **Settings → AI control (MCP)**. Enable the local server, keep automatic connection checked, and allow term

## 星数曲线

```mermaid
xychart-beta
    title "gemron/Termexo 星数(近 14 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-22"]
    y-axis "stars" 49 --> 137
    line [56, 58, 59, 61, 116, 123, 124, 125, 127, 128, 127, 128, 130, 130]
```

2026-11-23 56 → 2026-12-22 130（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `332941283fd7` · [字段定义](../../DATASET.md)*
