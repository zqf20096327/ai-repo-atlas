# slow-stack/mneme

⭐ 282 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/slow-stack/mneme) · [官网](https://www.npmjs.com/package/@modusensus/dsh-mneme) · 组织维护 · 中文 README

**给 AI agent 提供本机跨会话长期记忆的 DSH 插件/MCP 服务**

dsh-mneme 为 DeepSeek Harness 提供跨会话记忆：对话结束时自动蒸馏事实/偏好/决定，写入本机 SQLite 与十份可手改的 Markdown 镜像；空闲期 autoDream 合并重复、压缩陈旧；召回时四路检索融合排序注入上下文，冲突记忆冻结由用户裁决。可通过 dsh 插件命令、独立包 mneme-memory 的 stdio MCP server、独立 daemon 或 HTTP API 接入。要求 Node 24+（node:sqlite）与指定 DSH 版本范围；巩固/摘要默认走宿主模型，无需本产品 API Key。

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

- 记忆落为本机 SQLite + 十份可手改 Markdown 镜像，无私有格式锁定
- autoDream 空闲巩固：合并重复、压缩陈旧、归档过期，整理留快照与哈希可复现
- MCP 零依赖 stdio server（mneme-memory），提供六个记忆工具
- 本地嵌入模型后语义检索完全离线，无遥测无远程日志

## 适用场景

- 让 Claude Code / Cursor 等 MCP 客户端跨会话记住项目背景与偏好
- DeepSeek Harness 多次对话间保留已定决定，不必重复交代
- 需要记忆数据本地存储、可人工编辑导出的隐私场景

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L25: **dsh-mneme** 给 DeepSeek Harness 一份跨会话的记忆：对话结束，值得留下的部分自动蒸馏进本机；下次开口，相关的几条自己浮上来。记忆不是锁在向量库里的一堆浮点数——它落在本机的一份 SQLite，旁边配
> L87: |**MCP**|一个零依赖 stdio server（独立包 `mneme-memory`）；Claude Code / Cursor / Codex / OpenCode 等任何 MCP 客户端都能挂上六个记忆工具|
> L63: - **自动记住** — 对话结束时蒸馏出值得留的事实、偏好、决定，不需要你手动「保存到记忆」。

## 星数曲线

```mermaid
xychart-beta
    title "slow-stack/mneme 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-27", "2026-12-28"]
    y-axis "stars" 262 --> 283
    line [263, 264, 265, 267, 268, 270, 272, 273, 274, 275, 274, 275, 276, 277, 279, 281, 282, 282]
```

2026-11-29 263 → 2026-12-28 282（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9220c5109c66` · [字段定义](../../DATASET.md)*
