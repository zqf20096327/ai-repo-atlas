# gemron/Termexo

⭐ 116 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 组织维护 · 中文 README

**让一个 AI 操作其他编码 agent 的本地工作台**

基于 Tauri 2 与 Angular 22 的桌面工作台，将 Claude Code、Codex CLI、OpenCode、Pi Agent、Grok Build、Antigravity 六个编码 agent 运行在真实 PTY 终端中，按 workspace 组织项目。通过本地 MCP 服务器让已连接的 AI 查找终端、发送 prompt、提交并读取回复；提供浮动 HUD 显示运行状态与 token 用量、任务板、原生会话恢复、交接包，以及经自建 relay/局域网/VPN 的手机远程接入。MIT 许可，不含模型订阅。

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

- 本地 MCP 服务器让 AI 操作六个编码 agent 的终端（查找/发送/提交/读取回复）
- 浮动 HUD 显示各终端运行状态、token 用量与待审批提醒
- 支持恢复原生会话、handoff 交接包与 1–6 网格终端布局
- 自建 HTTPS relay 或信任局域网/VPN 实现手机重连，会话帧使用 AES-256-GCM

## 适用场景

- 多个编码 agent 并行跑任务时统一查看状态、处理审批
- 让一个 AI 自动查找并向另一个 agent 终端发送指令并读取实际回复
- 离开工位后用手机查看长任务进度并回复审批
- 用 workspace 按项目分组管理终端、布局与模型配置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: **Use MCP to let AI operate Claude Code, Codex, OpenCode, Pi Agent, Grok Build, and Antigravity terminals.**
> L53: With several AI coding tools running, you spend time sending requests, checking progress, and copying replies betwe

## 星数曲线

```mermaid
xychart-beta
    title "gemron/Termexo 星数(近 9 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 44 --> 122
    line [53, 50, 55, 56, 58, 59, 61, 116, 116]
```

2026-11-01 53 → 2026-12-04 116（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5dda3116acfc` · [字段定义](../../DATASET.md)*
