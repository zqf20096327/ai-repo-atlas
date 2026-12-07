# 0xTaoZ/brain-recall

⭐ 37 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/0xTaoZ/brain-recall) · 个人维护 · 中文 README

**给编码 agent 提供跨会话共享记忆的本地检索框架**

将 Claude Code、Codex、Gemini CLI、OpenCode、Cursor 等编码 agent 已产生的会话日志与记忆文件做原文索引（SQLite 全文 + trigram），提供规则层（git 版本化、人工审核）与证据层（按需搜索）两层结构；agent 通过 CLI 命令或 MCP 服务器搜索历史，返回带 file:line 出处的内容。全程无 LLM 调用、无网络、数据不出本机；ingest 阶段先移除凭据再入库，支持私有域隔离与 forget 删除。基准显示对历史工作问题的回答覆盖从 17/29 提升至 28/29，单次检索返回约 2k token。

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

- 对多 agent 原始会话日志做 verbatim 索引，检索无需 LLM 调用
- CLI 与 MCP 服务器两种接入方式，兼容任意 MCP 客户端
- ingest 前移除凭据，命中结果带出处标注防提示注入重放
- 可索引安装前已有的历史会话，无预热期

## 适用场景

- 让编码 agent 回答上次怎么修复、哪个版本被固定等历史问题
- 团队多个 agent 共享同一份约定与决策规则
- 在工作笔记本上离线检索 agent 历史，数据不出本机
- 压缩长会话前保留可检索的完整历史

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: **One memory framework for every coding agent, every model and every teammate.**
> L10: every new session starts blank. `brain-recall` turns everything your agents
> L37: In Cursor, Claude Desktop or any MCP client: `uvx brain-recall mcp` (details).

## 星数曲线

```mermaid
xychart-beta
    title "0xTaoZ/brain-recall 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-07"]
    y-axis "stars" 10 --> 39
    line [12, 37]
```

2026-12-06 12 → 2026-12-07 37（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7d408613acc3` · [字段定义](../../DATASET.md)*
