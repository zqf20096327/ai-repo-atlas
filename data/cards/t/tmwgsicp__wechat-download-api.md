# tmwgsicp/wechat-download-api

⭐ 1,280 · Python · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/tmwgsicp/wechat-download-api) · [官网](https://wechatrss.waytomaster.com) · 个人维护 · 中文 README

**微信公众号文章获取与 RSS 订阅 API 服务，支持多格式导出与 MCP 接入**

基于 Python/FastAPI 的自托管服务：通过微信公众平台扫码登录获取凭证，提供文章内容解析、公众号搜索、历史文章列表、RSS 2.0 订阅（含聚合源/分类源）等 HTTP 接口；支持整号文章一键导出为 Markdown/HTML/Word/PDF/EPUB/Excel/JSON 七种格式（纯读本地库不触发抓取）；内置 Chrome TLS 指纹模拟与 SOCKS5 代理池轮转做反风控。内置 MCP 服务供 Claude/Cursor 等 AI 客户端调用 6 个工具；需公众号管理员微信扫码，凭证约 4 天过期。提供 Docker、一键脚本、SaaS 托管三种使用方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务，6 个工具供 AI 客户端搜索、订阅、读文章（静态 Token 鉴权）
- 整号文章一键导出 7 种格式，纯读本地库、不触发抓取
- RSS 订阅含完整图文内容，支持聚合源/分类源与批量订阅
- Chrome TLS 指纹模拟 + SOCKS5 代理池轮转 + 三层自动限频

## 适用场景

- 订阅公众号并接入 FreshRSS/Feedly 等阅读器阅读全文
- 把整个公众号存量文章打包成 Markdown 喂给 AI 或导入 Obsidian
- 让 Claude/Cursor 等 AI 客户端直接搜索和读取公众号文章

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L17: - **RSS 订阅** — 订阅任意公众号，自动定时拉取新文章（**包含完整文章内容和图片**），生成标准 RSS 2.0 源，接入 FreshRSS / Feedly 等阅读器即可使用；支持**批量添加**（粘多个公众号名称一
> L18: - **MCP · AI 客户端接入** — 内置 MCP 服务，Claude / Codex / Cline / Cursor 等 AI 客户端可**直接搜索、订阅、读文章**（6 个工具，静态 Token 鉴权，单用户自托管无
> L20: - **多格式导出** — 单篇 markdown 增量同步（带 YAML frontmatter，导入 Obsidian / Logseq）；整号文章一键打包成 **Markdown / HTML / Word / PDF / 

## 星数曲线

```mermaid
xychart-beta
    title "tmwgsicp/wechat-download-api 星数(近 19 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-11"]
    y-axis "stars" 1228 --> 1284
    line [1232, 1237, 1238, 1240, 1243, 1247, 1249, 1251, 1254, 1263, 1265, 1266, 1267, 1271, 1273, 1276, 1278, 1280, 1280]
```

2026-11-12 1,232 → 2026-12-11 1,280（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `64baa679f926` · [字段定义](../../DATASET.md)*
