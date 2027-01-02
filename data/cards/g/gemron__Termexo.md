# gemron/Termexo

⭐ 132 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 组织维护 · 中文 README

**本地优先的 AI 编码代理工作台：统一管理多个 agent CLI**

Termexo 是一个本地优先的桌面工作台，为 Claude Code、Codex、OpenCode、Pi Agent、Grok Build、Antigravity、Kimi Code CLI、Amp CLI 等编码代理提供终端管理，覆盖 Windows/macOS/Linux。核心机制包括跨项目全局工作中心、跨代理项目记忆与交接、本地 MCP 服务器（让一个代理给另一个派任务）、手机远程回复与任务队列、GitHub Issue 转发与发布草稿生成。不附带模型订阅，需自行安装配置代理 CLI 与模型访问；Mac 构建未公证，Windows 签名尚在审批中。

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

- 一个工作中心查看所有项目中等待输入/审批/失败的代理
- 代理间会话交接：选择目标 CLI 与模型并携带上下文
- 本地 MCP 服务器支持自然语言让代理互相派任务
- 手机端通过自托管 relay/LAN/VPN 回复审批与排队检查

## 适用场景

- 同时管理多个项目的多个编码代理终端
- 让 Claude Code 实现变更、Codex 并排审查 diff
- 外出时用手机查看进度、回复审批、下发指令
- 把 GitHub Issue 转为任务并生成 beta 发布说明

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: Termexo is a local-first workbench for Claude Code, Codex, OpenCode, Pi Agent, Grok Build, Antigravity, Kimi Code C
> L108: MCP connects AI to Termexo. **Ask in everyday language; no tool names or code required.** Install and sign in to t
> L95: Install and configure your chosen agent CLI and model access; Termexo does not include a model subscription.

## 星数曲线

```mermaid
xychart-beta
    title "gemron/Termexo 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 115 --> 133
    line [116, 123, 124, 125, 127, 128, 127, 128, 130, 131, 130, 131, 132, 132]
```

2026-12-03 116 → 2027-01-02 132（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `cd035483bd2b` · [字段定义](../../DATASET.md)*
