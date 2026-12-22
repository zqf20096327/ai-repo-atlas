# saksham10arora-dotcom/ecx

⭐ 153 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/saksham10arora-dotcom/ecx) · [官网](https://claude.ai/plugins/id/2c8401dd-9c00-44a9-a6ad-5a3643bd47d3%40anthropic-plugin-directory?via=directory) · 个人维护

**给多个编码 Agent 提供共享记忆与危险命令拦截的工具**

面向同时使用多个编码 Agent 的开发者：让 Claude Code、Codex 等工具读写同一个笔记库（vault）与 hot.md，实现跨 Agent 的记忆共享与任务交接；每次 shell 命令执行前经 danger guard 检查；支持 Agent 间邮件、MCP 访问记忆、手机端同步笔记。通过 install.sh 安装，可加 --with-search/--with-mcp/--with-phone 等扩展；高级搜索需 Python 3.10+、Ollama 与数百 MB 磁盘；桌面应用标注为 coming soon，Windows 下部分 hooks 未启用。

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

- 多个编码 Agent 共享同一 vault 与 hot.md，跨工具任务交接
- danger guard 在每条 Bash 命令运行前检查，拦截如 rm -rf ~ 的命令
- 三级记忆检索：grep、qmd 关键词/向量搜索、ChromaDB+LightRAG 语义图搜索
- 提供 10 个 skills、ecx doctor 自检、--dry-run 预览与卸载

## 适用场景

- 在一个 Agent 开始任务、换另一个 Agent 继续，不必重复说明
- 拦截 Agent 生成的危险 shell 命令
- 合上笔记本后在手机上继续查看/编辑 Agent 记忆
- 让多个 Agent 通过邮件与盲草稿互相协作验证

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: **One memory for every coding agent you use, and one guard for all of them.**
> L24: Every agent you use reads the same notes folder (your vault) and the same `hot.md`, and sees the newest messages fr
> L33: |Memory|A vault and shared memory for Claude Code and Codex; every other agent through its `--with-<agent>` flag|An

## 星数曲线

```mermaid
xychart-beta
    title "saksham10arora-dotcom/ecx 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 152 --> 154
    line [153, 153]
```

2026-12-21 153 → 2026-12-22 153（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `a1e3ef864f76` · [字段定义](../../DATASET.md)*
