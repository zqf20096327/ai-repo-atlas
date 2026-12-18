# hyeonsang010716/OpenDocKit

⭐ 88 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/hyeonsang010716/OpenDocKit) · [官网](https://pypi.org/project/opendockit/) · 个人维护 · 中文 README

**把 PDF/Office/HWP 等文档转成 LLM 可用的 Markdown 的 Python 库**

单一 Python 函数的文档解析库：将 PDF、DOCX/PPTX/XLSX、HWP/HWPX、ODF、RTF、EPUB、HTML、邮件和图片转为结构保留的 Markdown，处理合并单元格、多栏 PDF、无边框表格、公式转 LaTeX 等边角情况。自带从零实现的 HWP 5.x 解析器，按内容而非扩展名识别文件类型，针对不可信上传有资源限制与独立工作进程隔离。无 GPU、无模型下载，转换离线且确定性；图片描述需自行接入视觉模型。提供 CLI、LangChain/LlamaIndex/LightRAG 加载器、MCP server 及 Dify、Claude Code 等插件。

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

- 覆盖 HWP/HWPX 等韩式办公文档的自研解析器，含 CP949 检测与 NFC 归一化
- 按内容而非扩展名识别文件类型并给出警告
- 图片/扫描页可接入 OpenAI、Claude 或 Gemini 描述或转写
- 提供 LangChain、LlamaIndex、LightRAG 加载器、MCP server 与 Dify/Claude Code/OpenClaw 插件

## 适用场景

- 为 RAG / 知识库预处理上传的各类文档
- 批量转换韩文 HWP 报告为 Markdown
- 通过 MCP 让本地 agent 读取机器上的文档
- 部署文档转换服务并隔离恶意上传文件

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3:  Turn any document into clean, LLM-ready Markdown.
> L143: opendockit-mcp --root ~/Documents     # MCP server: Claude, Cursor and other agents read your documents as Markdow
> L175: Installed next to Langflow 1.13 or later, OpenDocKit adds an **OpenDocKit**

## 星数曲线

```mermaid
xychart-beta
    title "hyeonsang010716/OpenDocKit 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 10 --> 95
    line [17, 37, 42, 43, 47, 49, 54, 55, 59, 65, 69, 71, 72, 73, 74, 77, 79, 80, 88]
```

2026-11-19 17 → 2026-12-18 88（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `b2357abb081f` · [字段定义](../../DATASET.md)*
