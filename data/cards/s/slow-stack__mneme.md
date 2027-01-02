# slow-stack/mneme

⭐ 283 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/slow-stack/mneme) · [官网](https://www.npmjs.com/package/@modusensus/dsh-mneme) · 组织维护 · 中文 README

**给 AI agent 提供跨会话长期记忆的本机插件**

面向 DeepSeek Harness 的记忆插件：对话结束时自动蒸馏事实、偏好与决定，存入本机 SQLite 与十份可手改的 Markdown 镜像；召回时四路并行检索、按热度/近因/重要度排序注入上下文；空闲期由 autoDream 合并重复、压缩陈旧、归档过期，冲突记忆冻结交用户裁决。另以零依赖 stdio server 形式提供 MCP 接口，供任意 MCP 客户端挂载六个记忆工具。要求 Node 24+ 与指定 DSH 版本，无遥测、无自有服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨会话记忆闭环：写入质量闸→SQLite/Markdown 存储→空闲巩固→四路召回→上下文注入
- 记忆以本机 SQLite 与 Markdown 镜像落盘，可读、可改、可导出，手改优先保留
- autoDream 空闲巩固留审计账目（输入快照、决策明细、结果哈希），可复现回放
- MCP stdio server（独立包 mneme-memory）支持 Claude Code/Cursor/Codex/OpenCode 等客户端

## 适用场景

- 让 AI 助手在多次会话间记住项目背景、偏好与已定决定
- 需要完全离线、无 API Key 的本地记忆方案
- 多个 agent/工作区按作用域隔离共享同一份记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L25: **dsh-mneme** 给 DeepSeek Harness 一份跨会话的记忆：对话结束，值得留下的部分自动蒸馏进本机；下次开口，相关的几条自己浮上来。记忆不是锁在向量库里的一堆浮点数——它落在本机的一份 SQLite，旁边配
> L87: |**MCP**|一个零依赖 stdio server（独立包 `mneme-memory`）；Claude Code / Cursor / Codex / OpenCode 等任何 MCP 客户端都能挂上六个记忆工具|

## 星数曲线

```mermaid
xychart-beta
    title "slow-stack/mneme 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 267 --> 286
    line [268, 270, 272, 273, 274, 275, 274, 275, 276, 277, 279, 281, 282, 284, 285, 283, 283]
```

2026-12-04 268 → 2027-01-02 283（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ccb160c28c7f` · [字段定义](../../DATASET.md)*
