# rraahh133/Worse

⭐ 13 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/rraahh133/Worse) · [官网](https://rraahh133.github.io/Worse/) · 个人维护

**在一个 Rust 桌面应用中并排运行多家 AI 编码 agent，配额耗尽自动切换**

以单一 Rust 可执行文件（Slint UI）运行 Claude Code、Codex、Antigravity 等外部 agent CLI：通过 ACP 协议在 stdio 上驱动它们，不内嵌 LLM 运行时；另带一个自带的 ACP agent 接任意 OpenAI 兼容 API。当 agent 触发用量上限时按回退顺序续接同一会话（transcript 完整），会话记录存于本地 SQLite，可搜索/恢复/分叉/导入。支持 subagent 委派（内置 MCP 服务器）、多账号/密钥池轮换、手机远程操控与可拖拽的 widget 布局。Windows/macOS/Linux 提供下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用量上限触发时按回退顺序将同一会话移交下一个 agent 或账号
- 通过 ACP 协议驱动外部 agent CLI，不内嵌 LLM 运行时
- 内置 MCP 服务器支持 subagent 委派、共享记忆与 computer use
- 会话记录统一存本地 SQLite，可搜索、恢复、分叉、导入

## 适用场景

- 同时使用多个编码 agent 并在它们之间切换而不等限额重置
- 让一个 agent 把例行改动委派给更便宜的 API 模型
- 用手机远程查看和操控正在运行的 agent 会话
- 统一管理多个 API key / 多个 Claude 账号轮换使用

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L96: - **Agents talk a standard protocol.** Harness does not embed an LLM runtime. It drives external
> L97:  agent CLIs over the Agent Client Protocol (ACP)
> L107: Harness does not replace the Claude Code, Codex or Antigravity CLIs: it runs them. What it adds is

## 星数曲线

```mermaid
xychart-beta
    title "rraahh133/Worse 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-17", "2026-12-23", "2027-01-01"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-03 10 → 2027-01-01 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `65245268fde4` · [字段定义](../../DATASET.md)*
