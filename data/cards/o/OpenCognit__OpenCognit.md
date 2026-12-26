# OpenCognit/OpenCognit

⭐ 226 · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/OpenCognit/OpenCognit) · [官网](https://opencognit.com) · 组织维护

**一个窗口统一运行与编排多个编码 agent 的桌面应用**

Electron 桌面应用，把 Claude Code、Codex、Gemini CLI、Kimi 等编码 agent 以真实 PTY 终端并列运行在同一界面：一个 agent 可作为编排者给其他 agent 分发编号任务与文件集，所有 shell 命令先按用户规则拦截（阻止/询问/警告），提交前扫描密钥。提供 A–D 分级的统一 harness、文件冲突实时图、会话恢复与检查点、本地日志的 token 统计。现为商业软件（免费版 4 agent/2 项目，Pro 一次性付费），本地运行、不发送遥测；原开源平台已停止，代码在 legacy 分支。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并列运行多个编码 CLI agent，支持多账号隔离
- 编排者 agent 分发任务，限制各 agent 可写文件且任务不重叠
- 命令执行前的 guardrails 规则拦截与提交密钥扫描
- 统一 harness：共享 AGENTS.md、MCP 服务器与 A–D 健康分级

## 适用场景

- 在同一个界面同时管理多个编码 agent 会话
- 让一个 agent 分派任务给多个 agent 并审查结果
- 统计各 CLI 的 token 用量与项目维度消耗

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: Run Claude Code, Codex, Gemini, Kimi and more in real terminals, side by side. Let one of them orchestrate the other
> L27: - **Many agents, one place.** Real PTY sessions for each CLI, in a focus view or a grid. Several logins per CLI (wo
> L38: Every coding CLI brings its own instructions, tools and approvals. OpenCognit puts **one harness** on top: the same

## 星数曲线

```mermaid
xychart-beta
    title "OpenCognit/OpenCognit 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 248
    line [4, 160, 179, 178, 179, 178, 179, 203, 202, 226]
```

2026-11-30 4 → 2026-12-26 226（+222）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `d692d6bea938` · [字段定义](../../DATASET.md)*
