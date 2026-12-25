# Aransok/mozuk

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/Aransok/mozuk) · [官网](https://aransok.github.io/mozuk/) · 个人维护

**给 Claude Code 提供本地离线会话记忆的 MCP 工具**

以 MCP 服务器与 Claude Code 插件形式运行：将每段会话转录脱敏后压缩归档到本地磁盘，建立关键词加本地嵌入的混合搜索索引（mozuk_history 工具），会话开始时自动输出上次任务、最新决策与下一步。提供加密 restic 备份、mozuk doctor 自检、机密模式规则，Forge 功能可从会话记录起草技能草稿待用户批准。Alpha 阶段，需 Python 3.11+ 与 uv，语义搜索需 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 关键词 + 本地 bge-m3 嵌入的混合搜索，弱匹配会被标注为 weak
- 会话开始自动交接：上次任务、最新决策、下一步
- 写入前按模式脱敏 API 密钥、令牌、密码等机密信息
- 加密 restic 备份与 mozuk doctor 自检并给出修复命令

## 适用场景

- 让新 Claude Code 会话自动知道上次工作进展
- 在本地搜索过去会话中的决策记录
- 防止 Claude Code 清理旧会话后历史丢失

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Mozuk is an offline memory for Claude Code: it keeps every session on your own disk, scrubbed of secrets, lets Clau
> L36: - **Searches your history**: the `mozuk_history` MCP tool finds past sessions by keyword and
> L121: - The MCP server gives Claude the `mozuk_history` tool.

## 星数曲线

```mermaid
xychart-beta
    title "Aransok/mozuk 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e7988bd414bb` · [字段定义](../../DATASET.md)*
