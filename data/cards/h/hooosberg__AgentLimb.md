# hooosberg/AgentLimb

⭐ 95 · JavaScript · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/hooosberg/AgentLimb) · [官网](https://agentlimb.com/) · 个人维护 · 中文 README

**让任意 MCP AI agent 驱动真实 Chrome 的浏览器控制扩展**

由 Chrome 扩展与本地 MCP host 组成的浏览器控制层：agent 通过 stdio MCP 经本地 HTTP/SSE 桥接与扩展通信，扩展以 CDP 持久调试会话操作页面。首次授权方式是复制一段连接提示词，30 分钟窗口内第一个连接的 AI 自动被信任，无需确认页与配对码。提供 16 个浏览器工具（含批量提交 20 个动作的 browser_batch），支持多 Chrome 配置文件路由、后台标签页操作、每客户端独立信任与单控制器串行执行。全部本地运行，零 npm 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个浏览器控制工具，browser_batch 单次提交最多 20 个动作
- 复制提示词即完成首次授权，30 分钟窗口内首个连接的 AI 自动信任
- 多 Chrome 配置文件自动识别与 browser 参数路由
- SSE 长连接推送 + 持久 CDP 会话，后台标签页可操作

## 适用场景

- 让 Claude Code、Codex、Cursor 等 MCP 客户端操作我本地的 Chrome
- 多账号场景下让 AI 按配置文件分别操作不同浏览器
- 自动化网页表单填写与页面信息读取

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: A universal browser-control extension: it gives any MCP-capable agent hands, so it can drive your Chrome.
> L67: Three roles, zero dependencies (Node built-ins and plain JS only — no npm packages):

## 星数曲线

```mermaid
xychart-beta
    title "hooosberg/AgentLimb 星数(近 22 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 53 --> 98
    line [56, 57, 58, 56, 64, 67, 68, 69, 71, 75, 77, 78, 81, 80, 82, 83, 86, 90, 92, 94, 95, 95]
```

2026-10-28 56 → 2026-11-30 95（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9c6825f00717` · [字段定义](../../DATASET.md)*
