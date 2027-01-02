# OpenCognit/OpenCognit

⭐ 339 · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/OpenCognit/OpenCognit) · [官网](https://opencognit.com) · 组织维护

**把多个编程 agent CLI 集中到一个桌面窗口编排与核验**

面向开发者的桌面应用，将 Claude Code、Codex、Gemini CLI、Kimi 等 CLI agent 以真实 PTY 会话集中运行，支持会话网格、多账号隔离、编排 agent 分发编号任务、autopilot 任务板、shell 命令守门规则与提交前密钥扫描。统一 AGENTS.md、MCP 服务器与守门配置，并按 A–D 评级 agent 环境质量。本仓库曾为开源 agent 平台，现已停更于 legacy 分支，现产品为闭源桌面应用，采用免费（4 agent/2 项目）加一次性买断 Pro 的模式。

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

- 多 CLI agent 并行会话（PTY 网格、多账号隔离、会话恢复与检查点）
- 编排 agent 分发编号任务，限制各 agent 写入范围与任务不重叠
- 统一 harness：同一 AGENTS.md、MCP 服务器与守门规则，并输出 A–D 评级
- 本地运行，无遥测，token 用量从本地日志统计

## 适用场景

- 在同一窗口同时管理多个编程 CLI agent 和多套账号
- 让编排 agent 把任务分派给其他 agent 并核验结果
- 夜间由 autopilot 处理任务板上的卡片，只合入通过测试的产出

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: Run Claude Code, Codex, Gemini, Kimi and more side by side, as conversations or in real terminals. Let one of them o
> L23: > **This repository used to host the open-source OpenCognit agent platform.** That project is discontinued. Its cod
> L42: Every coding CLI brings its own instructions, tools and approvals. OpenCognit puts **one harness** on top: the same

## 星数曲线

```mermaid
xychart-beta
    title "OpenCognit/OpenCognit 星数(近 13 点)"
    x-axis ["2026-11-30", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 0 --> 372
    line [4, 160, 179, 178, 179, 178, 179, 203, 202, 226, 227, 339, 339]
```

2026-11-30 4 → 2027-01-02 339（+335）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `bbf71ccdcf4b` · [字段定义](../../DATASET.md)*
