# nirholas/extract-llms-docs

⭐ 36 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/nirholas/extract-llms-docs) · [官网](https://llm.energy) · 个人维护

**为 AI agent 抓取转换 llms.txt/install.md 文档的 Web 应用与 MCP 服务**

以 Next.js Web 应用、REST API 和 MCP server 三种形态提供：从任意网站抓取 llms.txt、llms-full.txt 与 install.md，按章节拆分为 markdown 文件并生成 AGENT-GUIDE.md 与 token 统计，导出 Markdown/JSON/YAML/ZIP。托管实例免账号免 API key，限速 30 次/分钟。附加功能：批量处理最多 50 URL、19 个站点目录、llms.txt 向导生成器，以及调用 Claude 生成 install.md 的功能（需服务器配置 ANTHROPIC_API_KEY，托管实例未配置）。代码公开但许可为专有。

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

- REST API 提供 extract/validate/batch/download/generate-install 端点
- MCP server 提供 11 个只读工具与 3 个 prompt，可经 stdio 或 Streamable HTTP 运行
- 输出按章节拆分的 markdown、AGENT-GUIDE.md 与 token 计数
- install.md 生成器支持 GitHub 仓库、URL 抓取与手动向导三种模式

## 适用场景

- 把网站文档转换为 markdown 供 Cursor、Windsurf 等 AI 编码助手使用
- 通过 MCP 在 Claude Desktop/Code 中检索与抽取站点文档
- 为尚未提供 llms.txt 的项目生成 llms.txt 或 install.md

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3:  llm.energy (extract-llms-docs) is a web app, REST API and MCP server that extracts llms.txt and install.md document
> L46: |🔌 **MCP Server**|Integrate with Claude Desktop, Cursor, and more|

## 星数曲线

```mermaid
xychart-beta
    title "nirholas/extract-llms-docs 星数(近 4 点)"
    x-axis ["2026-10-19", "2026-10-22", "2026-12-20", "2026-12-22"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-10-19 34 → 2026-12-22 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `30be30d12db2` · [字段定义](../../DATASET.md)*
