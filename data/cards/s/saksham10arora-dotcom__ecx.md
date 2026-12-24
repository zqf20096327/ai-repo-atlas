# saksham10arora-dotcom/ecx

⭐ 156 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/saksham10arora-dotcom/ecx) · [官网](https://claude.ai/plugins/id/2c8401dd-9c00-44a9-a6ad-5a3643bd47d3%40anthropic-plugin-directory?via=directory) · 个人维护 · 中文 README

**为多个编码 Agent 提供共享记忆、危险命令防护与手机访问的工具**

ECX 以插件和安装脚本形式运行在 Claude Code、Codex、Cursor、OpenCode 等编码 Agent 旁：所有 Agent 读取同一个笔记 vault 与 hot.md 共享记忆，支持 Agent 间邮件传递与语音口令跨 Agent 交接；在 Claude Code 中对每条 shell 命令执行 danger guard 检查。提供 qmd 关键词/向量搜索、MCP 服务器、手机 vault 同步（经私有 GitHub 仓库）、10 个 skills 与 ecx doctor 检查。安装要求 git、Python 3.9+ 及 Claude Code 或 Codex；Windows 上 --with-cline 与部分 hook 不可用。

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

- 跨 Agent 共享记忆：一个 vault 与 hot.md 供所有支持的 Agent 读取
- Claude Code 中的 danger guard 在每条 Bash 命令执行前检查
- 三级记忆检索：grep 基础级、qmd 关键词/向量搜索、ChromaDB+LightRAG 高级级
- --with-phone 将 vault 同步到私有 GitHub 仓库供手机访问

## 适用场景

- 在一个 Agent 中开始任务、在另一个 Agent 中继续而无需重复说明
- 拦截 Claude Code 中的危险 shell 命令（如 rm -rf ~）
- 合上笔记本后在手机上继续访问与检索笔记
- 为 vault 建立关键词或语义搜索索引

## 场景标签

`Agent 记忆` `知识库管理` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L16: **One memory for every coding agent you use, plus a danger guard for Claude Code.**
> L18: Works with Claude Code, Codex, Antigravity, OpenCode, Cursor / Grok Build, Copilot CLI, Cline and Amp.
> L24: Every agent you use reads the same notes folder (your vault) and the same `hot.md`, and sees the newest messages fr

## 星数曲线

```mermaid
xychart-beta
    title "saksham10arora-dotcom/ecx 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 152 --> 157
    line [153, 155, 156]
```

2026-12-21 153 → 2026-12-24 156（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `e2b2b7ac99eb` · [字段定义](../../DATASET.md)*
