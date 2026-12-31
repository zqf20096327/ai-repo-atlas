# lucasmartins-ai/lcc

⭐ 22 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lucasmartins-ai/lcc) · [官网](https://lookadev.com/en/lcc) · 个人维护

**给 coding agent 压缩会话上下文且保留逐字节可召回原文的 CLI**

lcc（Local Context Compiler）针对 Claude Code、Codex CLI 等 coding agent 的会话文件做上下文压缩：被移除的工具输出存入本地 stash，保留占位符标注行数与大小，可通过 recall 哈希校验后取回，用户与助手消息逐字节保留。以 CLI、MCP server 和 Claude Code 插件三种形态提供；默认判定器在本地 CPU 的纯 Python 上运行，无 API key、无网络，唯一联网命令是 fetch-tokenizer。作者自报在其 299 个长会话上中位削减 21.8%，并邀请用户在 Discussions 提交自己的测量结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 移除内容逐字节可恢复：stash 存储 + 哈希校验的 recall 命令
- 每次压缩生成 JSON 报告，lcc explain 给出每块保留/移除的理由
- 默认路径本地 CPU 运行，无 API key、无网络（LCC_DISABLE_NETWORK 可禁用远程 jev）
- 提供 Claude Code 插件、MCP server 与 CLI 三种接入形态

## 适用场景

- Claude Code 会话接近上下文窗口时压缩而非摘要
- 事后找回被压缩掉的报错、路径或工具输出原文
- 跨 agent 交接：生成包含请求、改动文件与 stash id 的 handoff 包

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L4: lcc cuts what the model does not need, keeps everything else byte for byte, and writes a receipt.
> L56: **Works with** Claude Code (plugin, hooks and session files) · Codex CLI (rollout files, MCP) ·
> L149: - **Local.** The default judges run on your CPU in plain Python. No API key, no network.

## 星数曲线

```mermaid
xychart-beta
    title "lucasmartins-ai/lcc 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-26", "2026-12-31"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-12-02 20 → 2026-12-31 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `eed168748071` · [字段定义](../../DATASET.md)*
