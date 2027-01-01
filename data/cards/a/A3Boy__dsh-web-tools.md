# A3Boy/dsh-web-tools

⭐ 50 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/A3Boy/dsh-web-tools) · 个人维护 · 中文 README

**给 DSH/MCP 客户端提供多源网页搜索与抓取的插件**

为 DeepSeek Harness（DSH）及 MCP 客户端提供网页搜索与页面读取能力的插件：提供 web_search、web_fetch、web_read 三个工具，内置 10 个搜索源并支持自定义 REST JSON 端点；按 provider 做多密钥轮换、冷却与自动故障转移，支持单发/对冲/RRF 融合三种并发模式。web_read 在本地用 BM25 按字符预算截取相关段落。另通过 CDP 驱动本地 Chrome/Edge 读取小红书与 X 的内容及评论。需 Node.js 22+，README 明确警示小红书/X 账号有被风控的风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 10 个 provider 加自定义 JSON 搜索源预设
- 多密钥轮换、冷却与自动 provider 故障转移
- web_read 本地 BM25 按字符预算截取段落并带分节大纲
- CDP 驱动本地浏览器的小红书/X 内容与评论提取

## 适用场景

- 给 DSH 或 Cursor 等 MCP 客户端接入多搜索源并自动切换
- 让 agent 只读取长页面的相关段落以节省上下文
- 检索小红书笔记/评论或 X 推文串等平台内容

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Reliable multi-provider web search and page reading for DeepSeek Harness (DSH) and MCP clients**
> L38: - **Works inside DSH or standalone via MCP**: Ships both as a native DSH Web plugin and as a standard stdio MCP ser

## 星数曲线

```mermaid
xychart-beta
    title "A3Boy/dsh-web-tools 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-18", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 45 --> 53
    line [46, 47, 49, 51, 52, 50, 50]
```

2026-12-02 46 → 2027-01-01 50（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9a11c95ac4a3` · [字段定义](../../DATASET.md)*
