# gemron/Termexo

⭐ 124 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 个人维护 · 中文 README

**用一个 AI 通过 MCP 操控本地多个编码 Agent 的桌面工作台**

基于 Tauri 2 与 Angular 22 的本地优先桌面工作台，运行在 Windows/macOS/Linux 的真实 PTY 终端中管理 Claude Code、Codex、OpenCode、Pi Agent、Grok Build、Antigravity 六种编码 Agent。通过本地 MCP 服务器让已连接的 AI 查找终端、发送提示、提交并读取回复；提供工作区组织、悬浮 HUD 状态视图、原生会话恢复、任务看板，以及经自托管 relay/局域网/VPN 的手机重连。MCP 与远程访问默认关闭；不含模型订阅，需自行安装 Agent CLI 与模型访问。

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

- 本地 MCP 服务器让 AI 查找终端、发送提示、提交并读取实际回复
- 六种 Agent 真实终端并排运行，按项目分组为工作区
- 悬浮 HUD 显示运行中的 Agent、token 用量与通知
- 自托管 relay/可信局域网/VPN 从手机重连，会话帧使用 AES-256-GCM 加密

## 适用场景

- 同时跑多个编码 Agent 任务时集中查看谁在等待输入或审批
- 让一个 AI 自动向另一个 Agent 的终端发送指令并读取结果
- 离开工位时用手机检查进度、答复审批、继续下达指令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L34: **Use MCP to let AI operate Claude Code, Codex, OpenCode, Pi Agent, Grok Build, and Antigravity terminals.**
> L60: With several AI coding tools running, you spend time sending requests, checking progress, and copying replies betwe
> L97: Install and configure your chosen agent CLI and model access; Termexo does not include a model subscription.

## 星数曲线

```mermaid
xychart-beta
    title "gemron/Termexo 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-19", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 43 --> 131
    line [50, 55, 56, 58, 59, 61, 116, 123, 124, 124]
```

2026-11-07 50 → 2026-12-07 124（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1ade1c31391a` · [字段定义](../../DATASET.md)*
