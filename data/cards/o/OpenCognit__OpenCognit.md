# OpenCognit/OpenCognit

⭐ 339 · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/OpenCognit/OpenCognit) · [官网](https://opencognit.com) · 组织维护

**在一个桌面窗口并行运行与编排多个编程 agent 的工具**

桌面应用，将 Claude Code、Codex、Gemini CLI、Kimi 等 CLI agent 放在同一界面并行运行，支持会话网格、可回溯编辑的对话、编排 agent 分派任务、任务板 autopilot、命令级 guardrails（拦截/询问/警告）与密钥扫描。通过各厂商已有订阅本地运行，无遥测。原开源平台已停更（legacy 分支保留 MIT），现为专有桌面产品，免费版限 4 个并发 agent 与 2 个项目，Pro 为一次性付费。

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

- 多 CLI agent 并行会话（PTY）与编排分派，agent 文件写入范围受限且任务不重叠
- 每个 shell 命令按规则检查，提交前扫描密钥
- 统一 harness：同一 AGENTS.md、MCP 服务器与 guardrails，并给出 A-D 分级
- token 用量统计来自各 CLI 本地日志

## 适用场景

- 同时管理多个编程 CLI agent 的会话
- 让编排 agent 把任务分派给其他 agent 并自动验证
- 夜间用任务板自动处理卡片并通过本地测试筛选结果
- 统计各 CLI 的 token 消耗与开销

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: Run Claude Code, Codex, Gemini, Kimi and more side by side, as conversations or in real terminals. Let one of them o
> L41: Every coding CLI brings its own instructions, tools and approvals. OpenCognit puts **one harness** on top: the same
> L95: OpenCognit runs on your machine and uses the subscriptions you already have with each CLI vendor. It has no server 

## 星数曲线

```mermaid
xychart-beta
    title "OpenCognit/OpenCognit 星数(近 13 点)"
    x-axis ["2026-11-30", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 372
    line [4, 160, 179, 178, 179, 178, 179, 203, 202, 226, 227, 339, 339]
```

2026-11-30 4 → 2027-01-01 339（+335）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `30d84e338b1c` · [字段定义](../../DATASET.md)*
