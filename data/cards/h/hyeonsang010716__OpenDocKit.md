# hyeonsang010716/OpenDocKit

⭐ 139 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/hyeonsang010716/OpenDocKit) · [官网](https://pypi.org/project/opendockit/) · 个人维护

**把 PDF/Office/HWP 等文档转成 LLM 可用 Markdown 的 Python 库**

提供单一 Python 函数将 PDF、DOCX、PPTX、XLSX、HWP/HWPX、ODF、RTF、EPUB、HTML、邮件与图片转为 Markdown，保留合并单元格、多栏、脚注、公式等结构，并按内容而非扩展名检测格式。支持 chunk 切分与大纲输出，可接入 LangChain/LlamaIndex 加载器、MCP server、Dify 插件等；图片与扫描页可调用 OpenAI/Anthropic/Gemini 视觉模型描述或转录。无需 GPU 与模型下载，MIT 许可；Windows 上旧解析器对超长嵌套 HTML/邮件内容可能丢失并告警。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从零实现的 HWP 5.x 解析器，针对韩文公文表格与 CP949 编码
- 内容检测格式并给出警告，隔离 worker 进程限制内存与时间
- 图片可由 OpenAI/Claude/Gemini 视觉模型描述或仅转录
- 提供 LangChain/LlamaIndex 加载器、MCP server、Dify/Open WebUI/Hermes/Claude Code/OpenClaw 插件

## 适用场景

- 批量把韩文 HWP 报告和 Excel 转成 Markdown 供 LLM 检索
- 为 RAG 流水线按标题切块并保留表格表头
- 在 Dify 工作流中接入 HWP/HWPX 文件转换工具
- 让 Claude/Cursor 等 agent 通过 MCP 读取本地文档

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3:  Turn any document into clean, LLM-ready Markdown.
> L50: - **At home in Python.** One `pip install` and one function. There are loaders for LangChain, LlamaIndex and
> L175: opendockit-mcp --root ~/Documents     # MCP server: Claude, Cursor and other agents read your documents as Markdow

## 星数曲线

```mermaid
xychart-beta
    title "hyeonsang010716/OpenDocKit 星数(近 20 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 33 --> 148
    line [42, 43, 47, 49, 54, 55, 59, 65, 69, 71, 72, 73, 74, 77, 79, 80, 88, 98, 111, 139]
```

2026-11-22 42 → 2026-12-21 139（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `03aa1d16256b` · [字段定义](../../DATASET.md)*
