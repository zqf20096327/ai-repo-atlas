# hooosberg/AgentLimb

⭐ 95 · JavaScript · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/hooosberg/AgentLimb) · [官网](https://agentlimb.com/) · 个人维护 · 中文 README

**让 MCP AI 代理驱动真实 Chrome 的浏览器控制扩展**

由三部分组成的本地浏览器控制方案：Chrome MV3 扩展（侧面板、content 脚本、service worker）、本地 MCP host（stdio MCP 服务器 + 127.0.0.1 HTTP/SSE 桥接）和复制授权提示。任何 MCP 客户端通过复制连接提示在 30 分钟窗口内完成首次授权，无确认页面与配对码。提供 16 个工具（标签页、导航、表单、javascript_eval、截图、network/console 读取、browser_batch 等），支持最多 6 个 host 并存、多浏览器/多 profile 路由、后台标签页操作与任务锁串行执行。零 npm 依赖，仅用 Node 内置模块。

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

- 16 个浏览器控制工具，browser_batch 单次最多提交 20 个动作
- SSE 长连接推送 + 持久化 debugger attach，支持后台标签页操作
- 多浏览器/多 profile 路由，工具可选 browser 参数并自动消歧
- 30 分钟 intake 窗口授权机制，按客户端分别保存信任

## 适用场景

- 让 Claude Code/Cursor 等 MCP 客户端代我操作真实浏览器页面
- 多账号场景下让 AI 在多个 Chrome profile 间路由执行任务
- 本地环境下自动化网页表单填写与页面信息读取

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: A universal browser-control extension: it gives any MCP-capable agent hands, so it can drive your Chrome.
> L59: ┌─────────────┐  stdio MCP   ┌──────────────────────┐  SSE (push)  ┌─────────────────────┐
> L74: |Local host|`host/` `bin/`|MCP stdio server + local HTTP/SSE bridge|

## 星数曲线

```mermaid
xychart-beta
    title "hooosberg/AgentLimb 星数(近 21 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 53 --> 98
    line [56, 57, 58, 56, 64, 67, 68, 69, 71, 75, 77, 78, 81, 80, 82, 83, 86, 90, 92, 94, 95]
```

2026-10-27 56 → 2026-11-29 95（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `d50c292fe076` · [字段定义](../../DATASET.md)*
