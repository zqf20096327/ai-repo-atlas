# hyeonsang010716/OpenDocKit

⭐ 73 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/hyeonsang010716/OpenDocKit) · [官网](https://pypi.org/project/opendockit/) · 个人维护

**给开发者的文档转 LLM 可用 Markdown 工具，含韩国 HWP 解析**

提供单函数 convert_file 的 Python 库与 CLI，将 PDF、Office、HWP/HWPX、ODF、RTF、EPUB、HTML、邮件与图片转换为 Markdown，保留表格合并单元格、脚注、公式转 LaTeX 等结构。自带 HWP 5.x 解析器与基于内容的格式检测；不可信文件在带内存/时间限制的隔离 worker 进程中处理。图片与扫描页可接 OpenAI/Claude/Gemini 视觉模型描述；提供 LangChain/LlamaIndex/LightRAG loader、MCP server 及 Dify/Open WebUI 等插件。需 Python 3.12+；遗留 .doc/.ppt 的图片需装 LibreOffice。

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

- 从头实现的 HWP 5.x/HWPX 解析器，支持 CP949 检测与 NFC 归一化
- 按内容而非扩展名检测格式，对 zip 炸弹等做边界限制并在隔离进程运行
- 图片可接 OpenAI/Claude/Gemini 视觉模型描述或仅转录文字
- 提供 LangChain/LlamaIndex/LightRAG loader 与 MCP server

## 适用场景

- 把韩国办公的 HWP 报告转成 LLM 可读的 Markdown
- 为 RAG 流水线按页/幻灯片/工作表切分文档
- 在服务端安全处理用户上传的不可信文件

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3:  Turn any document into clean, LLM-ready Markdown.
> L45: - **At home in Python.** One `pip install` and one function. There are loaders for LangChain, LlamaIndex and
> L141: opendockit-mcp --root ~/Documents     # MCP server: Claude, Cursor and other agents read your documents as Markdow

## 星数曲线

```mermaid
xychart-beta
    title "hyeonsang010716/OpenDocKit 星数(近 16 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 6 --> 79
    line [12, 16, 17, 37, 42, 43, 47, 49, 54, 55, 59, 65, 69, 71, 72, 73]
```

2026-11-15 12 → 2026-12-07 73（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `cafb70e17b96` · [字段定义](../../DATASET.md)*
