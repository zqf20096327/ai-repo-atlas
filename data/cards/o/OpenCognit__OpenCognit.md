# OpenCognit/OpenCognit

⭐ 227 · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/OpenCognit/OpenCognit) · [官网](https://opencognit.com) · 组织维护

**桌面应用集中管理并编排多个编码 agent CLI**

桌面应用，将 Claude Code、Codex、Gemini、Kimi 等 CLI agent 放入同一窗口并行运行：每个 CLI 使用真实 PTY 会话，支持一个 agent 作为编排者向其他 agent 分发编号任务与文件。任务看板含 autopilot，可在夜间按限定自动处理卡片，仅通过测试的结果进入项目。所有 agent 共享同一 harness（AGENTS.md、MCP 服务器、防护规则），并按 A-D 分级提示配置偏差。所有 shell 命令先按规则检查，提交前扫描密钥，本地运行、无遥测。前开源平台已停止，现为专有商业产品，legacy 分支保留 MIT 代码。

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

- 多 CLI agent 并行会话与编排者分发编号任务
- 统一 harness：AGENTS.md、MCP 服务器与防护规则，A-D 分级
- 命令拦截检查与提交前密钥扫描
- 从本地日志统计各 CLI token 用量

## 适用场景

- 在同一界面同时运行并监督多个编码 agent
- 夜间让 autopilot 自动完成看板任务并通过测试验收
- 统一管理各 agent 的规则配置与 token 消耗

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: Run Claude Code, Codex, Gemini, Kimi and more in real terminals, side by side. Let one of them orchestrate the other
> L23: > **This repository used to host the open-source OpenCognit agent platform.** That project is discontinued. Its cod
> L39: Every coding CLI brings its own instructions, tools and approvals. OpenCognit puts **one harness** on top: the same

## 星数曲线

```mermaid
xychart-beta
    title "OpenCognit/OpenCognit 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30"]
    y-axis "stars" 0 --> 249
    line [4, 160, 179, 178, 179, 178, 179, 203, 202, 226, 227]
```

2026-11-30 4 → 2026-12-30 227（+223）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `825df5a74ab7` · [字段定义](../../DATASET.md)*
