# OpenCognit/OpenCognit

⭐ 226 · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/OpenCognit/OpenCognit) · [官网](https://opencognit.com) · 组织维护

**多编码 agent 桌面编排器：同窗运行并核查各 CLI agent**

桌面应用，把 Claude Code、Codex、Gemini、Kimi 等 CLI agent 放进真实 PTY 终端并排运行，由一个编排 agent 给其他 agent 分派编号任务与文件集，任务互不重叠；结果经测试检查后才能进入项目，shell 命令按用户规则做拦截/询问/警告的守门，提交前扫描密钥。附带按导入分组的代码图谱、任务板自动执行（独立 worktree）、本地 token 用量统计。使用用户已有的各 CLI 订阅，本地运行、无遥测。Linux/Windows 提供安装包，macOS Apple Silicon 为 beta。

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

- 多 CLI agent 并排运行，一个编排 agent 分派任务与文件集
- 执行前守门：shell 命令按规则拦截/询问/警告，提交前扫描密钥
- 统一 harness：共享 AGENTS.md、MCP 服务器与 A–D 分级检查
- 从本地日志汇总各 CLI 的 token 用量

## 适用场景

- 在同一窗口管理多个编码 CLI agent 协作
- 夜间让自动任务板在独立 worktree 中完成卡片任务
- 统计各 agent CLI 的每日/每模型 token 消耗

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: Run Claude Code, Codex, Gemini, Kimi and more in real terminals, side by side. Let one of them orchestrate the other
> L23: > **This repository used to host the open-source OpenCognit agent platform.** That project is discontinued. Its cod
> L39: Every coding CLI brings its own instructions, tools and approvals. OpenCognit puts **one harness** on top: the same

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `6aa9e4410c40` · [字段定义](../../DATASET.md)*
