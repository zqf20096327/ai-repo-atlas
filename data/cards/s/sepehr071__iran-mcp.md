# sepehr071/iran-mcp

⭐ 326 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/sepehr071/iran-mcp) · [官网](https://mcpfarsi.ir) · 个人维护

**为 AI agent 接入伊朗网站服务的 97 个 MCP 服务器集合**

一组面向波斯语互联网的 MCP 服务器与 Agent Skills，覆盖电商比价、分类信息、出行、地图、招聘、财经、法律、税务、天气等约 30 个类别的本地网站。每个服务器将一个站点的非公开 API 封装为只读 MCP 工具，价格统一以 Toman 计。以 PyPI 上的 Python 包形式发布，可用 uvx 运行，也可作为 Claude Code 插件或其他 agent（Codex、Cursor、Gemini CLI 等）的 Skills 安装；payping、bale、swapwallet 需用户自有账户令牌。许可为 PolyForm Noncommercial。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 97 个 MCP 服务器、1168 个工具，覆盖 30 余个类别
- 每个服务器封装一个伊朗网站的真实 API，价格统一为 Toman
- 可作为 Claude Code 插件市场安装，或以 Agent Skills 形式供 Codex/Cursor/Gemini CLI 使用
- 支持代理列表轮换与可选浏览器回退以应对机器人检测

## 适用场景

- 让 Claude/Cursor 等助手查询伊朗网站的商品比价与优惠
- 组合多个服务器用一句话完成机票、住宿、预约医生等查询
- 为波斯语用户构建接入本地网站数据的 AI agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: 94 unofficial, open-source Persian-web MCP servers for Digikala, Torob, Divar, Snappfood, Jabama, MrBilit, Alibaba, 
> L174: real (undocumented) API, tests it, and exposes it as clean MCP tools with prices in **Toman**. `exiryab-mcp`,
> L192: Every server is a small Python package on PyPI, run with `uvx`, except

## 星数曲线

```mermaid
xychart-beta
    title "sepehr071/iran-mcp 星数(近 20 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 256 --> 332
    line [262, 269, 273, 278, 281, 284, 295, 301, 303, 304, 305, 307, 310, 311, 312, 316, 318, 323, 325, 326]
```

2026-11-17 262 → 2026-12-16 326（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `dfc1910df93c` · [字段定义](../../DATASET.md)*
