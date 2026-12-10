# vitorsilverio/pdfsift

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/vitorsilverio/pdfsift) · 个人维护

**给 LLM agent 用的 PDF 转结构化 Markdown 命令行工具**

基于纯启发式的 PDF 转 Markdown 工具，输出阅读顺序正确的标题、段落、列表与表格，去除页眉页脚与行末连字符，不使用 AI 模型、不做 OCR、不访问网络。提供 info/toc 子命令、--pages 选页、--json 输出与 MCP server，便于 agent 按需读取；二进制预构建覆盖三大平台，经 npm/PyPI/Homebrew/Cargo 等多渠道分发，输出格式自 1.0.0 起冻结并保证确定性。扫描页仅存图并提示需 OCR，无文本标签的矢量图不渲染。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯启发式转换：无 AI 模型、无 OCR、无网络访问，输出确定性
- 支持 MCP server 与官方 MCP Registry 收录，提供 pdf_info/pdf_toc/pdf_to_markdown 工具
- 处理双栏阅读顺序、跨页段落合并、GFM 表格、脚注、加密与旋转页
- 多渠道安装：npm/PyPI/Homebrew/Shell 脚本/Cargo，各渠道内置 PDFium

## 适用场景

- 让 agent 通过 MCP 读取 PDF 的目录、指定页或全文 Markdown
- 把学术论文或报告转换为保留标题与表格结构的 Markdown
- 需要离线、无网络的数据处理环境中批量转换 PDF

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: **PDF → structured Markdown, built for LLM agents.** Headings, paragraphs, lists and tables in reading order, with r
> L52: - **MCP:** `claude mcp add pdfsift -- npx -y @vitorsilverio/pdfsift mcp` (Claude Code), or `{"command": "npx", "arg
> L118: - The output contract, frozen since 1.0.0, is in docs/usage.md (output contract, warnings, exit codes, MCP setup);

## 星数曲线

```mermaid
xychart-beta
    title "vitorsilverio/pdfsift 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-04 3 → 2026-12-10 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `83a97033dc9e` · [字段定义](../../DATASET.md)*
