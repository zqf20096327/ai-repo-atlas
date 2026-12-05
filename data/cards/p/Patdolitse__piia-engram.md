# Patdolitse/piia-engram

⭐ 166 · Python · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/Patdolitse/piia-engram) · [官网](https://pypi.org/project/piia-engram/) · 个人维护 · 中文 README

**给 MCP 编码工具用户提供跨工具可携带的本地 AI 身份记忆层**

本地优先的个人 AI 身份/知识层，以 pip 包形式安装，通过 MCP server 向 Claude Code、Codex、Cursor 等 16 种编码工具提供启动身份与长期知识读取。数据以 JSON/Markdown 存于 ~/.engram/，用户可查看、编辑、审批 AI 写入（高风险写入需人工确认，strict 模式全量把关），并提供 Memory Lens 只读预览、会话洞察提取、playbook 自动抽取与工具注册表。核心为本地文件存储，默认无网络调用（仅匿名遥测与版本检查，可关闭）；不含云账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一本地存储跨 MCP 工具共享身份与知识，附跨客户端连续性证据分级
- Memory Lens 只读预览暴露/扣留内容，凭证类信息脱敏
- 用户审批治理：高风险写入待审，ENGRAM_APPROVAL=strict 可全量把关
- 19 个核心 + 40 个进阶 MCP 工具；会话洞察提取与 playbook 自动生成

## 适用场景

- 在 Claude Code、Codex、Cursor 之间切换时保持同一份身份与偏好上下文
- 让 AI 记住个人代码规范、质量标准与历史决策，避免每次对话从零开始
- 以本地可审计方式管理 AI 记忆，控制哪些字段可被读取

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: Claude Code, Codex, Cursor, Windsurf, and other MCP-compatible tools can start from the same AI work identity layer 
> L29: > **TL;DR:** piia-engram is a local-first personal AI identity layer. It helps multiple coding agents start from th
> L117: |MCP tools|**19 Core** (loaded by default) + **40 Advanced** (opt-in via `ENGRAM_TOOLS=all`)|

## 星数曲线

```mermaid
xychart-beta
    title "Patdolitse/piia-engram 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-12-05"]
    y-axis "stars" 162 --> 167
    line [165, 163, 165, 166, 166]
```

2026-11-02 165 → 2026-12-05 166（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cfaced751e3e` · [字段定义](../../DATASET.md)*
