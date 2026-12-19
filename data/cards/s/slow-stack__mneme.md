# slow-stack/mneme

⭐ 279 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/slow-stack/mneme) · [官网](https://www.npmjs.com/package/@modusensus/dsh-mneme) · 组织维护 · 中文 README

**给 AI agent 提供跨会话长期记忆的本机插件**

面向 DeepSeek Harness 的长期记忆插件：会话结束时自动蒸馏事实、偏好与决定存入本机 SQLite 并生成十份可手改的 Markdown 镜像；下次对话按热度、近因、重要度排序注入相关记忆；空闲时段由 autoDream 合并重复、压缩陈旧、归档过期；冲突记忆冻结后由用户裁决。除以 DSH 插件形式运行外，还提供零依赖 MCP stdio server（独立包 mneme-memory）、独立 daemon 与 HTTP API 接入方式。要求 Node 24+，巩固与摘要默认走已配置的宿主模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨会话记忆存储于本机 SQLite 加十份可手工编辑的 Markdown 镜像
- autoDream 空闲巩固：合并重复、压缩陈旧、归档过期
- 四路并行召回并融合排序注入会话上下文
- 通过 MCP server 供 Claude Code / Cursor / Codex / OpenCode 等客户端挂载六个记忆工具

## 适用场景

- 让 AI 助手在多次对话间记住项目背景、偏好与决定
- 以本地离线方式存储 agent 记忆，不依赖远程服务
- 通过 MCP 把同一份记忆库接入多个编码客户端
- 需要可审计、可手工接管记忆内容的 agent 系统

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L25: **dsh-mneme** 给 DeepSeek Harness 一份跨会话的记忆：对话结束，值得留下的部分自动蒸馏进本机；下次开口，相关的几条自己浮上来。记忆不是锁在向量库里的一堆浮点数——它落在本机的一份 SQLite，旁边配
> L87: |**MCP**|一个零依赖 stdio server（独立包 `mneme-memory`）；Claude Code / Cursor / Codex / OpenCode 等任何 MCP 客户端都能挂上六个记忆工具|

## 星数曲线

```mermaid
xychart-beta
    title "slow-stack/mneme 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 239 --> 282
    line [242, 246, 250, 254, 255, 258, 261, 263, 264, 265, 267, 268, 270, 272, 273, 274, 275, 274, 275, 276, 277, 279]
```

2026-11-20 242 → 2026-12-19 279（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9c1b88dee96f` · [字段定义](../../DATASET.md)*
