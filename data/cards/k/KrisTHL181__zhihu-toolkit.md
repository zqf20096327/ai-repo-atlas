# KrisTHL181/zhihu-toolkit

⭐ 36 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/KrisTHL181/zhihu-toolkit) · 个人维护

**把终端变成知乎客户端：抓取、下载、发布与 Markdown 导出**

非官方的知乎 CLI 与 Python 工具包：认证一次后可在终端内浏览热榜/回答/日报、搜索、将文章与回答保存为带 YAML frontmatter 的 Markdown、批量导出 JSON、用 Markdown 发布和编辑内容，并提供投票/评论/私信等社交操作。请求经 ZSE v4 签名并用 curl_cffi 模拟 Chrome TLS；支持多账号 profile、登录自动续期与增量下载。以 pip 包分发，另提供 Python 只读库 API 和可选的 MCP server 入口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览/搜索/下载/发布/分析全流程在命令行完成，无需浏览器
- 内容导出为带 YAML frontmatter 的 Markdown，批量下载支持增量跳过与并发控制
- ZSE v4 请求签名 + curl_cffi 模拟 Chrome TLS 指纹
- 可选 extras：NLP 词频/词云/聚类、创作者收入可视化、LLM 依赖与 MCP server

## 适用场景

- 把知乎文章和回答批量存成 Markdown 接入笔记系统
- 备份自己在知乎的创作与活动数据为结构化 JSON
- 用 Markdown 本地写稿后一键发布到知乎
- 在终端里刷热榜和推荐流

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L15: **zhihu-cli** turns your terminal into a full-featured Zhihu client. Authenticate once, then browse, search, downlo
> L92: Batch-export your creations, activity history, answers, and articles as structured JSON. Scrape exports are plain a
> L150: pip install "zhihu-toolkit[mcp]"          # click2mcp (the zhihu-mcp server entry point)

## 星数曲线

```mermaid
xychart-beta
    title "KrisTHL181/zhihu-toolkit 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 32 --> 37
    line [33, 34, 35, 36, 36]
```

2026-12-04 33 → 2027-01-02 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5d213fab98f8` · [字段定义](../../DATASET.md)*
