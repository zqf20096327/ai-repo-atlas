# hyeonsang010716/OpenDocKit

⭐ 80 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/hyeonsang010716/OpenDocKit) · [官网](https://pypi.org/project/opendockit/) · 个人维护

**为开发者将 PDF/Office/HWP 等文档转为 LLM 可用的 Markdown**

一个 Python 文档转换库：通过单个 convert_file 函数把 PDF、DOCX、PPTX、XLSX、HWP/HWPX、ODF、RTF、EPUB、HTML、邮件和图片转换为 Markdown，保留合并单元格、多栏 PDF、脚注、公式（转 LaTeX）等结构。无需 GPU、无需下载模型，离线确定性运行；图片与扫描页可接入 OpenAI/Anthropic/Gemini 视觉模型描述或转录。提供 LangChain/LlamaIndex/LightRAG 加载器、MCP server、CLI 及 Dify、Open WebUI 等集成。MIT 许可，需 Python 3.11.5+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从零实现的 HWP 5.x/HWPX 解析器，支持韩文办公文档
- 按内容而非扩展名检测格式，对不可信上传有内存/时间限制的隔离 worker 进程
- 提供 LangChain、LlamaIndex、LightRAG、MCP server、Dify、Open WebUI 等集成
- max_chars 字符预算在超限时直接停止而非事后截断

## 适用场景

- 把韩文 HWP 报告或 Excel 表格转成 Markdown 供 RAG 系统索引
- 给 agent（MCP/Claude Code/Dify）提供本地文档的读取能力
- 批量将混合格式文档库统一转为 LLM 训练或检索用文本

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3:  Turn any document into clean, LLM-ready Markdown.
> L5:  One Python function. No GPU, no model to download, MIT licensed.
> L46: - **At home in Python.** One `pip install` and one function. There are loaders for LangChain, LlamaIndex and

## 星数曲线

```mermaid
xychart-beta
    title "hyeonsang010716/OpenDocKit 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 10 --> 86
    line [16, 17, 37, 42, 43, 47, 49, 54, 55, 59, 65, 69, 71, 72, 73, 74, 77, 79, 80, 80]
```

2026-11-18 16 → 2026-12-17 80（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `ea70e7581d58` · [字段定义](../../DATASET.md)*
