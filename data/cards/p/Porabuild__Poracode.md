# Porabuild/Poracode

⭐ 126 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Porabuild/Poracode) · [官网](https://poracode.com) · 组织维护

**多 AI 编码 Agent 的桌面聚合窗口：并排运行与管理**

跨平台桌面应用，将 Claude、Codex、Gemini、Copilot 等多个 AI 编码 Agent 汇聚在同一窗口并排运行，支持 TUI/GUI 混合布局、后台会话、会话持久化与检查点回滚。通过 ACP 注册表接入任意 Agent，内置 MCP 服务器让 Agent 操作线程、Git worktree、PR 与调度任务；另含并行对比实验、定时运行、技能市场、本地 Whisper 语音输入、Monaco 编辑器、SSH 远程机器与无 Electron 的独立服务器。用户需自备各 Agent 的订阅与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 14+ 个 Agent 并排运行，并可通过 ACP 注册表接入任意 Agent
- 内置 MCP 服务器：Agent 可创建线程、管理 Git worktree、开 PR、调度任务
- Crossagents 跨供应商委派与并行实验（AI judge 对比合并）
- 本地 Whisper 语音输入与 Apache-2.0 许可

## 适用场景

- 把多个 AI 编码 Agent 的会话集中到一个窗口管理
- 同一提示并行跑多个 Agent 并比较结果后合并
- 在手机或浏览器上远程跟进桌面端的 Agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6:  Run Claude, Codex, OpenCode, Gemini, Grok Build, Kimi Code, Qwen Code, Pi, Qoder, Factory Droid, Antigravity, Comma
> L14: ## Supported Agents
> L116: Install and run any agent from the Agent Client Protocol registry directly from settings.

## 星数曲线

```mermaid
xychart-beta
    title "Porabuild/Poracode 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-29", "2026-12-13", "2026-12-17"]
    y-axis "stars" 115 --> 127
    line [116, 121, 122, 123, 124, 125, 126, 126]
```

2026-11-06 116 → 2026-12-17 126（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b4af924a3e64` · [字段定义](../../DATASET.md)*
