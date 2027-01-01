# nihen/ah

⭐ 16 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nihen/ah) · 个人维护

**统一 CLI：搜索、检查并恢复多种 AI 编码 agent 的会话**

Rust 编写的 CLI 工具 `ah`，自动发现 Claude Code、Codex、Gemini CLI、Cursor、GitHub Copilot CLI、Grok CLI、opencode 等 12 种编码 agent 的会话文件，提供全文/正则搜索（按 user/assistant/tool-input/tool-output 分类）、会话浏览、按项目分组、跨 agent 的记忆与指令文件列表（CLAUDE.md、AGENTS.md 等）。默认只读，仅在显式执行 `resume` 时调用原始 agent 的恢复命令。支持 fzf 交互选择、JSON/TSV 结构化输出与远程主机搜索。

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

- 零配置发现 12 种 agent 的会话文件并统一检索
- 正则全文搜索覆盖对话、工具调用与输出，分类标签过滤
- `resume` 调用原始 agent 恢复命令，`--print` 仅显示不执行
- 列出各 agent 的全局/项目级记忆与指令文件路径

## 适用场景

- 不记得昨天的修改是在 Claude Code 还是 Cursor 里做的，跨 agent 搜索定位
- 恢复上一次未完成的编码 agent 会话继续工作
- 审计某个项目里所有 agent 的提示词与工具调用记录
- 统一查看各 agent 的 CLAUDE.md/AGENTS.md 等指令文件

## 场景标签

 · 领域:开发者工具/AI 编码 agent 基础设施

## 证据(README 行号)

> L3: **A**gent **H**istory — search, inspect, and resume coding-agent sessions from a single CLI.
> L5: `ah` discovers session files from Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot CLI, Antigravity CLI (`agy`

## 星数曲线

```mermaid
xychart-beta
    title "nihen/ah 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 18
    line [10, 11, 12, 13, 14, 15, 16, 17, 16, 16]
```

2026-12-03 10 → 2027-01-01 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `47fe035a0598` · [字段定义](../../DATASET.md)*
