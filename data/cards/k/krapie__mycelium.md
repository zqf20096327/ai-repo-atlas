# krapie/mycelium

⭐ 42 · JavaScript · MIT · 推送 2026-11-22 · [GitHub](https://github.com/krapie/mycelium) · [官网](https://tiny.kevinprk.com/mycelium-npm) · 个人维护 · 中文 README

**整理 AI 会话并把知识传递给下一次会话的开发者工具**

以 TUI/CLI 形式运行的会话管理工具：自动捕获 Claude Code、Codex、Kiro、OpenCode 的会话到本地 ~/.mycelium 存储，按项目/案例/服务分组，跨会话提炼可复用知识，新会话启动时自动继承上下文；提供 Clip 逐字保留对话片段，支持 /clip 命令、VS Code 扩展（同一 CLI 驱动）、英文/韩文界面切换。organize/autotag/knowledge 等功能调用用户自己的 claude/codex CLI 完成，本地运行、无服务器与遥测，Windows 需在 VS Code 集成终端运行。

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

- 自动捕获 Claude Code/Codex/Kiro/OpenCode 四类 agent 会话
- Context Flywheel 循环：capture→organize→learn→reuse
- Clip 逐字保留对话原文，供后续知识草稿引用
- 提供 TUI、CLI 与 VS Code 扩展三种使用形态，支持 en/ko 切换

## 适用场景

- 把散落的 AI 编码会话按项目归档整理
- 让下一次会话自动继承此前会话的知识与上下文
- 在多个 agent CLI 之间延续同一项工作（Handoff）
- 在受限组织内本地管理 AI 会话，无服务器依赖

## 场景标签

`知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: - **Capture**: Claude Code, Codex, Kiro, and OpenCode sessions land in one place, automatically.
> L49: > **Mycelium uses your own LLM usage.** `organize`, `autotag`, `knowledge`,
> L90: Sessions from Claude Code, Codex, Kiro, and OpenCode are captured automatically in the

## 星数曲线

```mermaid
xychart-beta
    title "krapie/mycelium 星数(近 2 点)"
    x-axis ["2026-10-29", "2026-12-01"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-10-29 42 → 2026-12-01 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `3a038e0e481a` · [字段定义](../../DATASET.md)*
