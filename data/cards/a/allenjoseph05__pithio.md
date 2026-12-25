# allenjoseph05/pithio

⭐ 28 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/allenjoseph05/pithio) · [官网](https://pithio.dev) · 个人维护

**AI 编码代理的本地上下文压缩器，削减工具输出的 token 开销**

以 hook、SDK 包装、MCP 网关和本地代理四种接入方式，在模型读取前压缩终端、API、日志、表格与文档等工具输出：内置小型嵌入模型按当前问题为段落打分，只保留相关部分并注明省略内容，原文以句柄存于本地，可按需取回。提供无损/仅重复/聚焦三级压缩说明、审计与统计命令。数据全部留在本机，原文默认保留 7 天。通过 install.sh/install.ps1、pip、npm、cargo 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 按当前问题动态压缩，内置嵌入模型本地打分，无需下载
- 原文按句柄本地存储，pithio more/grep/q 精确取回被省略部分
- 四类接入点：编码代理 hook、Python/Node SDK 包装、MCP 网关、本地 API 代理
- 每个输出标注压缩级别（lossless/repeats only/focused），支持审计与用量统计

## 适用场景

- 给 Claude Code、Codex、Cursor 等编码代理接入，减少工具输出的 token 消耗
- 在自己的 AI 应用中包装 Anthropic/OpenAI SDK 压缩消息
- 通过 MCP 网关为 MCP 客户端压缩服务器工具结果
- 在终端中用 pithio run 压缩任意 shell 命令输出

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: pithio shortens what your agents read from terminals, APIs, web pages and connected tools, before the model reads i
> L92: |Coding agents (hook)|Claude Code, Codex, Cursor, Antigravity, OpenCode|the user's request, the agent's reason for 
> L94: |MCP gateway (pithio serve), agent passes focus|MCP clients|the focus the agent passes|26%|72%|same engine; share r

## 星数曲线

```mermaid
xychart-beta
    title "allenjoseph05/pithio 星数(近 13 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3 --> 30
    line [5, 13, 16, 19, 20, 21, 22, 24, 23, 26, 27, 28, 28]
```

2026-12-06 5 → 2026-12-25 28（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `efd61751ddd7` · [字段定义](../../DATASET.md)*
