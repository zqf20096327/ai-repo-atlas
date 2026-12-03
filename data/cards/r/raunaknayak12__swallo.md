# raunaknayak12/swallo

⭐ 4 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/raunaknayak12/swallo) · [官网](https://pypi.org/project/swallo/) · 个人维护

**为多 agent LLM 工作流提供本地零网络上下文交接与人工审批**

本地优先、零网络的 Python 包与安全 CLI，用于在聊天 AI（ChatGPT、Claude、Gemini）与 agentic IDE（Claude Code、Cursor、Antigravity）之间传输结构化对话与调试上下文。上下文以完整性校验、schema 验证的 JSON 包形式传递，含密码学内容寻址、显式脱敏边界、Trojan Source 清洗；核心运行时不发起网络调用。提供 23 个子命令、MCP server（stdio）、审批账本哈希链与合并冲突解决；审批必须经交互式终端完成，MCP 不暴露 approve 工具。需 Python ≥3.11，运行时仅强依赖 pydantic。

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

- 零网络核心运行时，仅依赖 pydantic，可选依赖按需懒加载
- 23 个子命令：捕获、脱敏、合并、diff、审批账本、哈希链验证
- MCP server 暴露 6 个工具，审批门仅限交互式终端
- JSON 上下文包：密码学内容寻址、Trojan Source 清洗（CVE-2021-42574）

## 适用场景

- 在聊天助手与 IDE agent 之间安全移交任务上下文
- 团队要求上下文传递前经人工审查与密码学审批
- 审计 agent 接收内容的历史与完整性

## 场景标签

`多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: `swallo` is a local-first, zero-network Python package and security CLI tool designed to transport structured conve
> L95: |`swallo mcp`|`swallo mcp [--transport stdio]`|Start the Model Context Protocol (MCP) server.|
> L136: In accordance with security invariant ADR-007, **no approve tool is exposed via MCP**. Human review and approval s

## 星数曲线

```mermaid
xychart-beta
    title "raunaknayak12/swallo 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-02 4 → 2026-12-03 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `0ac5224427bd` · [字段定义](../../DATASET.md)*
