# iamtouchskyer/memex

⭐ 144 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/iamtouchskyer/memex) · [官网](https://memra.vercel.app) · 个人维护 · 中文 README

**给 AI 编程 agent 提供跨会话持久记忆的 MCP 工具**

基于 Zettelkasten 方法的 agent 记忆系统：agent 完成任务后将洞察保存为带 [[双向链接]] 的原子知识卡片，下次会话开始前召回相关卡片。卡片以 markdown 存于 ~/.memex/cards/，各客户端共享同一目录，可经 git 跨设备同步。集成方式含 Claude Code 插件（hooks + skills）与面向任意 MCP 客户端的 MCP Server（12 个工具），另提供 CLI（search/read/write/serve）与本地时间线/图视图浏览界面。隐私方面拒绝高置信度明文密钥并在保存前脱敏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- markdown + git 的卡片存储，无向量数据库与 embedding（可选本地 GGUF embedding 后端）
- MCP Server 提供 12 个工具，兼容任意 MCP 客户端；Claude Code 以插件形式提供自动召回
- 跨平台共享同一卡片目录，支持 GitHub/GitLab 私有仓库自动同步
- memex serve 提供时间线与图视图的本地浏览界面

## 适用场景

- 让 Claude Code / Cursor 等 agent 跨会话保留任务经验
- 用 git 在多台设备间同步 agent 记忆卡片
- 用 Obsidian/vim/grep 直接查看与编辑 agent 积累的知识卡

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Persistent memory for AI coding agents. Your agent remembers what it learned across sessions.
> L27: |**Any MCP client**|MCP Server|12 MCP tools, zero config|
> L100: memex search [query]          # search cards (ranked), or guidance / --list

## 星数曲线

```mermaid
xychart-beta
    title "iamtouchskyer/memex 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 143 --> 145
    line [144, 144]
```

2026-11-19 144 → 2026-12-18 144（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `dcca1c78e69a` · [字段定义](../../DATASET.md)*
