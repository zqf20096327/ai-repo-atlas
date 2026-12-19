# spaxe-dev/zen-mcp

⭐ 34 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/spaxe-dev/zen-mcp) · 个人维护

**让 MCP 客户端里的 AI agent 在 Zen Browser 中做后台研究**

一个 Node.js 实现的 MCP 服务器，供 Claude Code、Cursor 等支持 stdio 的 MCP 客户端启动，使 AI agent 能在 Zen Browser 内工作：后台打开并读取/搜索标签页、创建 Zen 原生空间与文件夹、在浏览器卡片中向用户提问，并通过 Evidence Mode 核验引用（定位原文并标注覆盖层）。提供 61 个工具、6 个资源、4 个 prompt，配套能力策略、审计日志、全局 Pause 与只读模式等管控机制。仅 Windows 经实测验证，macOS/Linux 仅有 CI 覆盖，处于 pre-1.0 状态，API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 61 个工具的后台页面读取/搜索/等待，不改变活动标签页
- Evidence Mode 在固定代码中定位引用原文并记录匹配方法与置信度
- 自有浏览器边界：nonce 校验启动的 Zen，拒绝接管用户窗口
- 四档能力策略、网站规则、JSONL 审计日志与全局 Pause

## 适用场景

- 让 Claude Code 或 Cursor 里的 agent 开多个后台标签页做资料汇总
- 要求 agent 给出的回答附带可在浏览器中核验的引文
- 用 Zen 空间与模板组织 agent 产出的研究项目

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: Zen MCP is an MCP server that lets an AI agent work inside Zen Browser using Zen's own spaces, folders, and tabs. T
> L32: - **People using an MCP client** such as Claude Code, Cursor, or another client that can launch a stdio server.

## 星数曲线

```mermaid
xychart-beta
    title "spaxe-dev/zen-mcp 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 9 --> 36
    line [11, 12, 11, 14, 24, 28, 30, 31, 32, 33, 34, 33, 34]
```

2026-11-20 11 → 2026-12-19 34（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `051ae77edd6e` · [字段定义](../../DATASET.md)*
