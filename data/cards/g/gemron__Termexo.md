# gemron/Termexo

⭐ 124 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 组织维护 · 中文 README

**本地工作台：让一个 AI 通过 MCP 操作六个编码代理终端**

基于 Tauri 2 与 Angular 22 的桌面工作台，运行于 Windows/macOS/Linux。它把 Claude Code、Codex、OpenCode、Pi Agent、Grok Build、Antigravity 六个编码代理 CLI 组织进真实 PTY 终端与工作区，通过本地 MCP 服务器让已连接的 AI 查找终端、发送提示、提交并读取回复；提供悬浮 HUD 状态监控、原生会话恢复、任务看板、交接包，以及经自建 relay/局域网/VPN 的手机重连。Termexo 不含模型订阅，需自行安装代理 CLI 与模型访问。MIT 许可，无需账号。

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

- 本地 MCP 服务器：AI 可查找终端、发送提示、读取实际回复
- 六个编码代理真实终端并排运行，工作区与任务看板组织
- 悬浮 HUD 显示运行中代理、token 用量与待审批提醒
- 自建 HTTPS relay 或局域网/VPN 从手机重连，AES-256-GCM 加密会话

## 适用场景

- 同时跑多个编码代理任务，集中查看哪个在等待我审批
- 让一个 AI 代替我向另一个代理的终端发指令并读取结果
- 离开电脑后用手机查看任务进度、回应审批

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L34: **Use MCP to let AI operate Claude Code, Codex, OpenCode, Pi Agent, Grok Build, and Antigravity terminals.**
> L38: All six agents run in real terminals on your PC. Termexo also organizes projects into workspaces, resumes native se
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `77974ac2a06a` · [字段定义](../../DATASET.md)*
