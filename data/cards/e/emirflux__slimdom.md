# emirflux/slimdom

⭐ 3 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/emirflux/slimdom) · [官网](https://ornitorank.me) · 个人维护 · 中文 README

**为 AI agent 将 HTML 压缩为结构化数据的 Rust CLI 与 MCP server**

以 3.20 MB Rust 二进制提供 HTML 到 agent 可读数据的转换：输出商品/目录结构化字段（名称、价格、库存、变体等）与带索引的可点击动作映射（[b1]/[a1] 等引用），自动解析相对 URL、跳过隐藏节点。内置 TLS、HTML5 解析器与 stdio MCP server，暴露 diet_html / diet_url 两个工具，可配置进 Claude Code、Cursor、Codex、Antigravity。面向给 agent 构建网页读取能力的开发者，README 自述面向 SSR/静态 HTML，不执行 JavaScript。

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

- 输出 [PRODUCT]/[CATALOG] 电商结构化字段与 [ACTIONS] 索引动作映射
- 内置 stdio MCP server，暴露 diet_html 与 diet_url 两个工具
- 单二进制约 1 ms 解析、零浏览器、不执行 JS
- 工具名保留对 dom-diet v0.3.0 的向后兼容

## 适用场景

- 给 Claude Code / Cursor 配置网页内容压缩的 MCP 工具
- 为 agent 提取商品页与目录页的结构化数据
- 替代无头浏览器抓取静态/SSR 页面以减少 token

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **3.20 MB Rust HTML-to-Agent reader & MCP server for Claude Code, Cursor & computer-use agents — cuts web tokens by 
> L90: ## MCP Server Configuration (Claude Code, Cursor, Codex, Antigravity)

## 星数曲线

```mermaid
xychart-beta
    title "emirflux/slimdom 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `df0d3f5f7747` · [字段定义](../../DATASET.md)*
