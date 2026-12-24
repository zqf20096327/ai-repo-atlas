# iiinno/RustScrapling

⭐ 140 · Rust · BSD-3-Clause · 推送 2026-12-23 · [GitHub](https://github.com/iiinno/RustScrapling) · [官网](https://iiinno.github.io/RustScrapling/) · 个人维护

**单二进制 Rust 网页抓取与研究引擎，供人类与 AI agent 获取网页内容**

RustScrapling 是以 Rust 重写的 Scrapling v0.5 实现，将 38 个命令整合为 14 个抓取相关命令：自动分层抓取（HTTP→浏览器→有头）、网络检索并生成带引用的 Markdown、站点爬取、元素选择、登录会话管理、受限 JSON API 提炼与常驻 daemon。面向 AI agent 设计：stdout 输出版本化 JSON、stderr 输出类型化错误、自动剥离隐藏提示注入文本，并通过 stdio/HTTP 提供 16 个工具的 MCP 服务器。默认浏览器为 Obscura，Chrome 处理 WAF 挑战；Seven 个上游选项不被支持，反爬成功率不保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 14 个命令的单二进制 CLI，冷启动 3.31 ms，静态链接 libxml2
- 分层自动升级抓取：HTTP → 无头浏览器 → 有头浏览器，daemon 按主机学习层级
- MCP 2026-07-28 服务器（16 工具）与 SKILL.md 输出，供 AI agent 接入
- 自动移除 display:none、零宽字符等隐藏提示注入文本

## 适用场景

- 把网页文章提取为干净的 Markdown/JSON 供 agent 消费
- 执行检索并并行抓取带引用的结果
- 在 HTML 结构变化后自适应重新定位元素继续抓取
- 把浏览器中的隐藏 XHR/GraphQL 接口提炼为纯 HTTP API

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L12:  Single-binary Rust web &amp; AI research engine — 14 acquisition commands, zero-DOM SSR hydration, AXTree, MCP 202
> L30: **RustScrapling** (`rustscrapling`, short alias `rscr`) is a single-binary web fetcher, AI research engine, and ext
> L42: |Connect to AI coding agents & MCP clients|`rustscrapling mcp` / `rscr skills get --compact`|Runs the 16 MCP tools 

## 星数曲线

```mermaid
xychart-beta
    title "iiinno/RustScrapling 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 128 --> 141
    line [129, 134, 136, 138, 140]
```

2026-12-17 129 → 2026-12-24 140（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5db65fee46a1` · [字段定义](../../DATASET.md)*
