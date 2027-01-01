# allenjoseph05/pithio

⭐ 31 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/allenjoseph05/pithio) · [官网](https://pithio.dev) · 个人维护

**为 AI 编码代理压缩工具输出的本地上下文压缩器**

以 hook、SDK、MCP 网关和本地代理四种接入方式，在模型读取前缩短编码代理从终端、API、网页与工具获得的内容：内置的小型嵌入模型按当前问题对段落打分，保留相关部分并标注省略级别，原文按句柄存于本机，可用 pithio more/grep/q/recall 按需取回。全部本地运行，默认保留原文 7 天（500 MB 上限），并按 lossless/repeats only/focused 三级标注说明处理方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hook 接入 Claude Code、Codex、Cursor、Antigravity、OpenCode 等编码代理
- 内置嵌入模型本地打分，无需下载、数据不出本机
- 省略内容按句柄存本机，pithio more/grep/q 可精确取回
- 提供 Python/Node SDK（pithio.wrap）与 MCP 网关（pithio serve）

## 适用场景

- 降低编码代理会话的工具输出 token 消耗
- 为自己的 AI 应用接入 SDK 压缩工具结果
- 代理长对话摘要后回查早期对话的确切细节
- 本地网络环境下管理 MCP 客户端的上下文占用

## 场景标签

 · 领域:LLM 基础设施/上下文工程

## 证据(README 行号)

> L14: pithio shortens what your agents read from terminals, APIs, web pages and connected tools, before the model reads i
> L92: |Coding agents (hook)|Claude Code, Codex, Cursor, Antigravity, OpenCode|the user's request, the agent's reason for 
> L94: |MCP gateway (pithio serve), agent passes focus|MCP clients|the focus the agent passes|26%|72%|same engine; share r

## 星数曲线

```mermaid
xychart-beta
    title "allenjoseph05/pithio 星数(近 15 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 33
    line [5, 13, 16, 19, 20, 21, 22, 24, 23, 26, 27, 28, 30, 31, 31]
```

2026-12-06 5 → 2027-01-01 31（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `81a224a6d4a0` · [字段定义](../../DATASET.md)*
