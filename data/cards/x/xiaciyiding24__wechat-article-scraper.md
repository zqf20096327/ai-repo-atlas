# xiaciyiding24/wechat-article-scraper

⭐ 3 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/xiaciyiding24/wechat-article-scraper) · [官网](https://github.com/xiaciyiding24/xiaciyiding24) · 个人维护 · 中文 README

**公众号文章爬取与知识库导出的 MCP 技能工具**

Python 编写的微信公众号图文采集工具：通过搜狗微信搜索发现文章、抓取全文，多线程并发并带线程安全限速、重试与熔断；采集结果可写入 SQLite FTS5 本地全文索引（BM25 排序），支持订阅查新、启发式去重与增量采集。导出 RAG JSONL 语料包、EPUB、Markdown/CSV/RSS，并可同步到 IMA / Dify Dataset / Obsidian；以 32 个工具的 MCP stdio 服务器交付，供 SKILL.md 兼容 Agent 调用。运行时仅依赖 requests，未配置知识库 API Key 时自动回退本地导出。注意：非微信官方 API，可能遇验证码与限流。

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

- 搜狗发现 + 全文抓取，多线程并发与线程安全限速、退避重试、熔断
- 本地 FTS5 全文检索（bigram 分词、BM25 排序），纯离线
- 导出 RAG JSONL / EPUB / Markdown / CSV / RSS，同步 IMA / Dify / Obsidian
- 以 MCP Server 提供 32 个工具，可由 SKILL.md 兼容 Agent 安装调用

## 适用场景

- 批量采集公众号文章并导出 Markdown 归档
- 为 Dify Dataset 或本地向量库准备 RAG 语料
- 按订阅组合定期查新公众号文章
- 把采集结果同步进 Obsidian / IMA 知识库

## 场景标签

`网页抓取` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L3: > **中文** · 公众号文章采集：搜狗发现 + 全文抓取，多线程并发 + 线程安全限速；采集之后可本地全文检索（FTS5）、导出 RAG 语料包与 EPUB 电子书、按订阅一键查新；导出 Markdown / Text / HT
> L56: - **MCP Server**：32 个工具，stdio JSON-RPC 2.0，帧通道固定 UTF-8（中文 Windows 的 ANSI 代码页不再被标题里的 emoji 崩掉）。

## 星数曲线

```mermaid
xychart-beta
    title "xiaciyiding24/wechat-article-scraper 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `78c97f2ac42f` · [字段定义](../../DATASET.md)*
