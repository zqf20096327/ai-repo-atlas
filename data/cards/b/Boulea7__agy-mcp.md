# Boulea7/agy-mcp

⭐ 29 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Boulea7/agy-mcp) · [官网](https://pypi.org/project/agy-mcp/) · 个人维护 · 中文 README

**把 Google Antigravity CLI 作为后端接入 MCP 客户端的桥接服务器**

MCP 服务器，向 Claude Code、Codex、Cursor 等 MCP 客户端转发代码审查请求，经 stdio→bridge 调用 agy 或 Gemini CLI。提供 11 个工具：同步提交、会话续接、后台任务（返回 job_id）、状态查询、事件流读取、结果获取、取消、会话列表、环境检查（agy_doctor）、技能安装与清理；支持 auto 模式在 agy 不可用时切换 Gemini CLI。需自行安装 agy 并交互登录；execute 模式需显式 allow_write=true，在独立 Git 工作树运行，README 明确提示不提供系统级沙箱。MIT 许可，Python 3.11+，uv tool 安装。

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

- 11 个类型化 MCP 工具，长任务经 agy_start 返回 job_id 异步跟踪
- auto 模式在 agy 不可用时尝试 Gemini CLI 的混合后端
- agy_doctor 环境与登录检查，支持 dry-run 预演且不调用模型
- execute 默认在独立 Git 工作树中隔离运行

## 适用场景

- 在 Claude Code/Codex/Cursor 中调用 agy 做代码审查
- 对长耗时审查任务后台启动并轮询进度
- 配置本地 MCP 客户端接入 agy 后端环境

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: 通过 MCP 把代码审查交给 Google Antigravity CLI（`agy`）。短任务直接取回结果，长任务可以先拿到 `job_id`，再查看进度。
> L11: `MCP → agymcp (stdio) → bridge → agy / gemini`
> L65: ## 11 个 MCP 工具

## 星数曲线

```mermaid
xychart-beta
    title "Boulea7/agy-mcp 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-22", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 24 --> 30
    line [25, 26, 27, 28, 29, 29]
```

2026-12-02 25 → 2027-01-01 29（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ea927320e30a` · [字段定义](../../DATASET.md)*
