# Panto92/Opencognit

⭐ 104 · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/Panto92/Opencognit) · [官网](https://opencognit.com) · 组织维护

**多编码 Agent 的桌面统一管理窗口：编排、执行与检查**

基于 Electron 的桌面应用，将 Claude Code、Codex、Gemini CLI、Kimi、Hermes 等编码 CLI 汇聚在同一窗口，为每个 CLI 提供真实 PTY 会话；支持一个 Agent 编排其他 Agent（分配编号任务与文件、任务不重叠）、统一 harness（共享 AGENTS.md 与 MCP 服务器）、命令执行前的 guardrails 检查与提交密钥扫描、文件读写实时图谱、会话恢复与 checkpoint、基于本地日志的 token 统计。需用户自备各 CLI 的订阅账号；免费版最多 4 个并发会话，完整版 69 欧元一次性买断，软件为专有许可。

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

- 一个窗口管理多个编码 CLI，每 CLI 可多账号分离会话
- 编排器分配任务并限制 Agent 写入范围，防止任务重叠
- 命令执行前的规则检查（阻止/询问/警告）与提交密钥扫描
- 从本地日志统计各 CLI 的 token 用量，无遥测、本地运行

## 适用场景

- 同时使用多个编码 CLI 并希望统一管理会话
- 让一个 Agent 编排其他 Agent 分工完成编码任务
- 对 Agent 要执行的 shell 命令做安全审查后再放行
- 统计团队各项目每天消耗的编码 Agent token

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: Run Claude Code, Codex, Gemini CLI, Kimi and Hermes side by side, let one of them orchestrate the others, and have e
> L26: - **An orchestrator that hands out work.** One agent starts others, gives each a numbered task and its own set of f
> L36: Every coding CLI brings its own instructions, tools and approvals. OpenCognit puts **one harness** on top: the same

## 星数曲线

```mermaid
xychart-beta
    title "Panto92/Opencognit 星数(近 7 点)"
    x-axis ["2026-10-18", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-30", "2026-12-05", "2026-12-06"]
    y-axis "stars" 42 --> 109
    line [47, 49, 50, 51, 55, 56, 104]
```

2026-10-18 47 → 2026-12-06 104（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `d3bd527e7a59` · [字段定义](../../DATASET.md)*
