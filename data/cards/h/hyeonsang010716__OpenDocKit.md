# hyeonsang010716/OpenDocKit

⭐ 163 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/hyeonsang010716/OpenDocKit) · [官网](https://pypi.org/project/opendockit/) · 个人维护

**把各类文档转成 LLM 可用 Markdown 的 Python 转换库**

一个 Python 文档转换库，提供单一 convert 函数与 CLI，将 PDF、Office、HWP/HWPX、ODF、RTF、EPUB、HTML、邮件与图片转换为 Markdown，保留合并单元格、多栏、脚注、公式（LaTeX）等结构；内置从零实现的 HWP 5.x 解析器与 CP949 检测，面向韩文办公文档场景。图片与扫描页可接入视觉模型描述或转录，PDF 表格与标题可用视觉模型校正。另有 LangChain/LlamaIndex/LightRAG 加载器、MCP server、Dify/Hermes/Claude Code 插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单函数转换 PDF/Office/HWP/EPUB 等 11 类格式为 Markdown
- 从零实现 HWP 5.x 解析器，支持 CP949 检测与 NFC 规范化
- 可选视觉模型描述图片、转录扫描页、校正 PDF 表格与标题
- 提供 MCP server、LangChain/LlamaIndex/LightRAG 加载器与 Dify/Hermes/Claude Code/Open WebUI 插件

## 适用场景

- 把韩文 HWP 报告与旧版 Office 文档接入 LLM 知识库
- 为 RAG 流水线按标题/表格切块并嵌入文档
- 让 Claude、Cursor 等 agent 通过 MCP 读取本地文档
- 在 Dify 工作流中转换 HWP/HWPX 文件供 LLM 节点使用

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3:  Turn any document into clean, LLM-ready Markdown.
> L5:  One Python function. No GPU, no model to download, MIT licensed.
> L46: - **Pictures read by the model you choose.** Pictures, charts and scanned pages are extracted and filtered. Plug in

## 星数曲线

```mermaid
xychart-beta
    title "hyeonsang010716/OpenDocKit 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 60 --> 171
    line [69, 71, 72, 73, 74, 77, 79, 80, 88, 98, 111, 139, 146, 148, 149, 152, 153, 157, 161, 162, 162]
```

2026-12-04 69 → 2027-01-02 162（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `33a0eaf01634` · [字段定义](../../DATASET.md)*
