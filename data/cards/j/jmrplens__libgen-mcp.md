# jmrplens/libgen-mcp

⭐ 61 · Go · MIT · 推送 2026-12-28 · [GitHub](https://github.com/jmrplens/libgen-mcp) · [官网](https://docs.jmrp.io/libgen-mcp/) · 个人维护

**Go 编写的 MCP server：让 AI 助手检索、下载并阅读书籍与论文**

以 MCP 协议向 Claude、Cursor、VS Code 等客户端提供四个工具（search/get_details/download/read），对接 Library Genesis 目录，并在目录无结果时按 auto 策略联合检索 Anna's Archive、arXiv、OpenAlex、Europe PMC、Crossref 等 10 个无密钥来源；支持 DOI/自由文本引用解析、BibTeX/RIS 等引文导出、文内搜索与分章节阅读、镜像自动发现与故障转移。交付为单静态二进制或容器，无需账号或 API key，四工具上下文占用约 6,800 tokens。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个 MCP 工具与四个引导式 prompt（acquire_book/research_topic/get_paper/download_troubleshoot）
- 10+ 开放获取来源联合检索与下载链，自动 failover，全部无密钥
- 引用解析与多格式引文导出（BibTeX/RIS/APA/MLA 等 9 种）
- 单静态二进制，提供 npm/PyPI/NuGet/Homebrew/Docker 等多种分发渠道

## 适用场景

- 让 AI 助手按自然语言找书、按 DOI 下载论文
- 检索后直接让助手分章阅读并总结书籍或论文
- 把粘贴的参考文献解析为 DOI 并导出指定引文格式
- 公共托管实例上不安装即试用 MCP 检索能力

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: libgen-mcp MCP server
> L17: **A Model Context Protocol (MCP) server, written in Go, for federated search, citation and reading of books, papers

## 星数曲线

```mermaid
xychart-beta
    title "jmrplens/libgen-mcp 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 42 --> 62
    line [43, 46, 47, 49, 50, 51, 53, 54, 55, 57, 56, 58, 59, 60, 61, 61]
```

2026-12-03 43 → 2027-01-01 61（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e3dd54ff1e68` · [字段定义](../../DATASET.md)*
