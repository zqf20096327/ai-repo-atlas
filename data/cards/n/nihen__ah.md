# nihen/ah

⭐ 16 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/nihen/ah) · 个人维护

**统一 CLI：搜索、查看并恢复多家 AI 编码 agent 的会话记录**

Rust 编写的命令行工具，从 Claude Code、Codex、Gemini CLI、Cursor、GitHub Copilot CLI 等 10 余个编码 agent 中发现会话文件，无需配置即可在当前目录搜索对话内容（用户/助手消息、工具调用与输出）、按正则定位具体片段并以 `show --at` 带上下文查看，还能调用原 agent 的 resume 命令恢复会话、按项目分组列出会话、跨 agent 列出记忆与指令文件。默认只读，仅在显式执行 resume 时运行命令；支持 fzf 交互选择、JSON/TSV 输出及远程主机搜索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零配置发现 10 余种 agent 的会话文件并统一搜索
- 正则全文检索定位到具体片段，支持 user/tool-input 等结构化过滤
- 调用原 agent 的 resume 命令恢复历史会话
- 跨 agent 汇总列出记忆与指令文件（CLAUDE.md/AGENTS.md 等）

## 适用场景

- 找回之前让 agent 做过的某次修改的对话上下文
- 在多个编码 agent 的会话记录中搜索特定关键词
- 恢复中断的 agent 会话继续工作
- 检查各 agent 读取的项目记忆与指令文件

## 场景标签

 · 领域:开发者工具/编码 agent 会话管理

## 证据(README 行号)

> L3: **A**gent **H**istory — search, inspect, and resume coding-agent sessions from a single CLI.
> L5: `ah` discovers session files from Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot CLI, Antigravity CLI (`agy`
> L7: Read-only by default. `ah` works directly on agent session files, lets you search and inspect them, and only execute

## 星数曲线

```mermaid
xychart-beta
    title "nihen/ah 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 9 --> 17
    line [10, 11, 12, 13, 14, 15, 16, 16]
```

2026-12-03 10 → 2026-12-26 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `98ec5af849aa` · [字段定义](../../DATASET.md)*
