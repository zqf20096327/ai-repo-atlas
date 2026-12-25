# Boulea7/agy-mcp

⭐ 28 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Boulea7/agy-mcp) · [官网](https://pypi.org/project/agy-mcp/) · 个人维护 · 中文 README

**让 MCP 客户端调用 Google Antigravity CLI 的 MCP 服务器**

以 stdio 方式运行的 MCP 服务器，封装 Google 的 agy CLI，使 Claude Code、Codex、Cursor 等 MCP 客户端能发起代码审查等任务。提供 11 个类型化工具：同步/后台提交、会话续接、job_id 进度查询、事件流读取、取消与本地会话清理；附带能力检测（agy_doctor）与可安装的 Skill 包。长任务先返回 job_id 再轮询结果；execute 模式需显式允许写入并在独立 Git 工作树运行，文档声明其不提供系统级沙箱。依赖 Python 3.11+、uv 及用户另行安装的 agy CLI。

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

- 11 个 MCP 工具：同步调用、后台任务、会话管理、状态查询与取消
- job_id 前缀轮询长任务，支持事件流读取（raw/claude/codex 格式）
- auto 模式在 agy 不可用时尝试 Gemini CLI
- execute 模式默认在独立 Git 工作树中运行，需显式 allow_write

## 适用场景

- 在 Claude Code / Codex / Cursor 中把审查任务交给 agy 执行
- 后台启动长任务并用 job_id 查询进度与取回结果
- 为多个 MCP 客户端安装协作 Skill 包

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: 通过 MCP 把代码审查交给 Google Antigravity CLI（`agy`）。短任务直接取回结果，长任务可以先拿到 `job_id`，再查看进度。
> L11: `MCP → agymcp (stdio) → bridge → agy / gemini`

## 星数曲线

```mermaid
xychart-beta
    title "Boulea7/agy-mcp 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 24 --> 29
    line [25, 26, 27, 28, 28]
```

2026-11-26 25 → 2026-12-25 28（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ca678f189633` · [字段定义](../../DATASET.md)*
