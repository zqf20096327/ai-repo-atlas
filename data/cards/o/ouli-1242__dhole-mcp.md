# ouli-1242/dhole-mcp

⭐ 10 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/ouli-1242/dhole-mcp) · 个人维护 · 中文 README

**MCP 服务器：让 AI 代理免密抓取、爬取与搜索互联网**

一个本地 MCP 服务器，向宿主（Claude Desktop/Cursor 等）注册 13 个网页工具：抓取 URL、页面操作、免密搜索、带引用的研究证据包、同域爬取、本地文档转 Markdown、RSS 增量读取与页面变更监控。零密钥零模型零遥测，反爬阶梯与 12 个免密搜索引擎内置；本地 cross-encoder 重排，缓存与凭据存于 ~/.dhole。也提供独立 CLI，逐条命令独立进程可进管道。无浏览器时自动降级为纯 HTTP。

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

- 13 个工具一次注册：抓取/搜索/爬取/页面操作/PDF/OCR/文档解析
- 12 个免密搜索引擎并行 + 八类纵向源，可选 7 个 keyed 后端
- 本地 cross-encoder 重排（bge-zh/mmarco），正文缓存与凭据全在本地
- CLI 与 MCP 同包：逐命令独立进程，stdout/stderr 分离可进管道

## 适用场景

- 让 Claude Desktop 或 Cursor 里的代理实时抓取今天的网页
- 为研究问题生成一份带 [n] URL 引用的证据包
- 监控页面变化并弹桌面通知
- 不开宿主直接命令行抓页面、搜索、爬站

## 场景标签

`网页抓取` `文档解析` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L20: Dhole 把这条断掉的路接回来：一个 MCP 服务器，装进任何宿主，AI 自己挑工具，你不用记命令。
> L98: |`web_search`|12 个免密引擎并行 + 本地重排，可顺带抓回前三条全文；另开八类纵向源（新闻 / 论文（arXiv + Crossref + OpenAlex）/ 问答 / 代码 / 社区 / 参考（Wikipedi

## 星数曲线

```mermaid
xychart-beta
    title "ouli-1242/dhole-mcp 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4699dd893587` · [字段定义](../../DATASET.md)*
