# Borys520/gpt-image-2-mcp

⭐ 16 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Borys520/gpt-image-2-mcp) · 个人维护

**将 OpenAI GPT 图像模型经 MCP 暴露给客户端的服务器**

一个 MCP 服务器，把 OpenAI 的 GPT Image 系列模型接入任意 MCP 客户端。提供 6 个工具：文生图、带参考图（最多 8 张）的图像编辑、多轮迭代编辑会话管理等；每次调用可指定模型版本，生成结果保存到磁盘并内联返回，附带 token 用量与成本估算。要求 Node.js ≥ 22 与 OpenAI API key；编辑请求默认走 /v1/images/edits 端点，失败时自动回退到 Responses API 路由。编辑会话仅存内存，服务器重启即失效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个工具覆盖文生图、参考图编辑与多轮迭代编辑会话
- 生成图像落盘保存并内联返回，附带用量与成本估算
- 编辑请求带回退路由机制，端点 400 时自动切到 Responses API
- 支持透明背景、自定义尺寸校验（调用前本地检查避免无效请求）

## 适用场景

- 在 Claude Desktop / Cursor 等客户端里直接生成图像
- 对草图或参考图做多轮迭代式修改
- 团队需要统一管理生成图像的落盘目录与项目隔离

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: An MCP server that exposes OpenAI's **GPT Image** models to any MCP client — Claude Desktop, Claude Code, Cursor, MC
> L25: Six tools:

## 星数曲线

```mermaid
xychart-beta
    title "Borys520/gpt-image-2-mcp 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-22", "2026-12-29"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-11-30 14 → 2026-12-29 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `182e4e8da90e` · [字段定义](../../DATASET.md)*
