# gemron/Termexo

⭐ 58 · TypeScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 个人维护 · 中文 README

**用 MCP 让一个 AI 操作其他编码 agent 的本地工作台**

基于 Tauri 2 与 Angular 22 的桌面工作台，在真实 PTY 终端中并排运行 Claude Code、Codex CLI、OpenCode、Pi Agent、Grok Build 与 Antigravity 六种 agent。核心机制是本地 MCP 服务器：连接的 AI 可查找其他 agent 的终端、发送提示、提交并读取实际回复，附等待输入/等待批准/完成/失败状态提示。支持工作区组织、原生会话恢复、交接包，以及通过自建 relay、可信局域网或 VPN 从手机重连。桌面端状态保持本地，远程访问默认关闭；不含模型订阅，需自装 agent CLI 与模型访问。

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

- 本地 MCP 服务器让 AI 查找、驱动并读取其他 agent 终端，六种 agent 支持自动连接
- 工作区按项目组织终端/布局/配置，原生会话可搜索恢复并支持交接包
- 自建 HTTPS relay 或可信 LAN/VPN 实现手机重连，会话帧用 AES-256-GCM 加密
- 任务板支持创建并执行任务（Claude Code、Codex、OpenCode、Pi Agent、Grok Build）

## 适用场景

- 同时运行多个 AI 编码工具并统一查看谁在等待批准
- 让一个 AI 代为向其他 agent 终端发指令并读取回复
- 离开电脑后从手机继续检查任务进度并处理审批
- 按项目整理终端、模型配置与会话，恢复昨日对话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: **Use MCP to let AI operate Claude Code, Codex, OpenCode, Pi Agent, Grok Build, and Antigravity terminals.**
> L31: All six agents run in real terminals on your PC. Termexo also organizes projects into workspaces, resumes native se
> L87: 1. Open **Settings → AI control (MCP)**. Enable the local server, keep automatic connection checked, and allow term

## 星数曲线

```mermaid
xychart-beta
    title "gemron/Termexo 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-28", "2026-11-29"]
    y-axis "stars" 49 --> 59
    line [50, 51, 52, 53, 50, 55, 56, 58, 58]
```

2026-10-27 50 → 2026-11-29 58（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c0dd0e2629b0` · [字段定义](../../DATASET.md)*
