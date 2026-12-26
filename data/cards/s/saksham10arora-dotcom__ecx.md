# saksham10arora-dotcom/ecx

⭐ 172 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/saksham10arora-dotcom/ecx) · [官网](https://claude.ai/plugins/id/2c8401dd-9c00-44a9-a6ad-5a3643bd47d3%40anthropic-plugin-directory?via=directory) · 个人维护

**给 Claude Code、Codex 等编码代理提供共享记忆的本地库**

ECX 让多个编码代理（Claude Code、Codex、Cursor、OpenCode 等）读写同一个本地 Markdown 记忆库（vault），代理间可互相留信（agent mail），并提供 MCP 服务器让外部客户端读取记忆。附带的 danger guard 在 Claude Code 中对每条 shell 命令做运行前检查。提供 Mac/Windows/Linux 桌面应用（免费下载）与终端脚本两种形态：install.sh 支持 dry-run、备份设置文件、qmd 关键词/向量搜索、ChromaDB+LightRAG 语义与知识图谱（经 Ollama）、GitHub 私有仓库手机同步及卸载。安装需要 git、Python 3.9+ 和至少一个已登录的代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多代理共享同一本地 Markdown 记忆库并互相留信
- Claude Code 每条 Bash 命令运行前的 danger guard
- 三级记忆检索：grep、qmd 关键词、ChromaDB+LightRAG 语义/知识图谱
- vault 经私有 GitHub 仓库同步到手机访问

## 适用场景

- 在 Claude Code 与 Codex 之间交接同一个任务，不必重复交代背景
- 让团队告知代理的约定（如统一用 pnpm）被所有代理共享
- 合上笔记本后用手机继续查看代理记忆
- 拦截并审查 Claude Code 即将执行的 shell 命令

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: **One memory for every coding agent you use, plus a danger guard for Claude Code.**
> L26: Every agent you use reads the same notes folder (your vault) and the same `hot.md`, and sees the newest messages fr

## 星数曲线

```mermaid
xychart-beta
    title "saksham10arora-dotcom/ecx 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 152 --> 173
    line [153, 155, 156, 172]
```

2026-12-21 153 → 2026-12-26 172（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `61cc9d03c268` · [字段定义](../../DATASET.md)*
