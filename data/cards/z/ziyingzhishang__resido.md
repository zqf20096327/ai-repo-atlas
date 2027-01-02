# ziyingzhishang/resido

⭐ 3 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ziyingzhishang/resido) · 个人维护 · 中文 README

**给长会话 AI 清理上下文噪声的 DeepSeek Harness 插件**

Resido 是 DeepSeek Harness（DSH）的上下文插件：自动折叠低信号上下文噪声，保持目标、硬约束与未完成计划在前，把会话视为在线加权工作集，支持回滚折叠。以 npm 包提供 @resido/dsh（DSH 插件，唯一支持自动折叠）、@resido/mcp（供 Claude Code/Cursor 等通过 MCP 使用约束保护与手动折叠）和 @resido/claude 原生插件。本地运行，无需账号与 API key，蒸馏仍调用宿主 LLM，有 token 与延迟成本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 折叠上下文噪声，保留目标、硬约束与未完成计划，可回滚
- 提供 @resido/mcp 零依赖服务器，支持 Claude Code /compact 守护
- 附带可复现的离线基准（bench:public / bench:longmem，无需 API key）
- 折叠后可查看 ΔSNR 与 re-read-miss 信号及 KV-cache 成本核对

## 适用场景

- 长会话中保持先前设定的规则仍然生效
- 在 Claude Code /compact 时保护硬约束不被丢弃
- 复现公开基准验证上下文清理效果

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: **Resido is a context plugin for DeepSeek Harness (DSH).** It automatically clears irrelevant context noise and kee
> L54: ## Using Resido with Claude Code & other agents (MCP)
> L56: Not on DSH? Use the zero-dependency **`@resido/mcp`** server to keep hard constraints intact across **`/compact`** 

## 星数曲线

```mermaid
xychart-beta
    title "ziyingzhishang/resido 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a9f8d9fec43c` · [字段定义](../../DATASET.md)*
