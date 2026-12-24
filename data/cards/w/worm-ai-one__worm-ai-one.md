# worm-ai-one/worm-ai-one

⭐ 3 · MIT · 推送 2026-12-21 · [GitHub](https://github.com/worm-ai-one/worm-ai-one) · [官网](https://worm-ai.one) · 个人维护

**为工程与安全团队提供云 IDE 与 OpenAI 兼容推理 API 的平台**

自称提供云端 IDE、多租户 Docker 沙箱与 OpenAI 兼容推理 API（api.worm-ai.one/v1），列出四个 262K 上下文的模型 ID（编码/安全/推理/旗舰档位），并挂接 SDK、MCP server、GitHub PR 审查 Action、API 示例、蓝图等仓库。README 仅以表格与外链形式描述生态，未给出本产品的安装命令或本地运行方式，主要入口为网站与 Telegram 联系方式。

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

- 提供 OpenAI 兼容推理端点 api.worm-ai.one/v1
- 列出 4 个模型 ID，上下文均标 262K，按标准/安全/推理/旗舰分层
- 提供 Node.js/TypeScript/Python SDK 与零依赖 MCP server 仓库
- 包含多租户 Docker 沙箱与 PR 安全审查 GitHub Action 仓库

## 适用场景

- 在云 IDE 中进行编码与自主迭代工作流
- 将 OpenAI 兼容端点接入 Cursor/Cline 等客户端
- 使用 PR 审查 Action 做代码与安全审查

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L20:     Dev --> API["OpenAI-Compatible API<br/>api.worm-ai.one/v1"]
> L37: |**`wormgpt-sdk`**|Official Node.js, TypeScript & Python SDK + Cursor/Cline configs|`Node.js` · `Python` · `SSE`|
> L43: |**`wormgpt-mcp-server`**|Zero-dependency MCP server for Cursor, Claude Desktop, Cline & Windsurf|`MCP` · `Node.js`

## 星数曲线

```mermaid
xychart-beta
    title "worm-ai-one/worm-ai-one 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `76300250b4ac` · [字段定义](../../DATASET.md)*
