# hyeonsang010716/OpenDocKit

⭐ 80 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/hyeonsang010716/OpenDocKit) · [官网](https://pypi.org/project/opendockit/) · 个人维护

**把 PDF/Office/HWP 等文档转成 LLM 可用的 Markdown 的 Python 库**

提供单一 Python 函数将 PDF、DOCX/PPTX/XLSX、HWP/HWPX、ODF、RTF、EPUB、HTML、邮件与图片转换为 Markdown，保留合并单元格、脚注、公式（转 LaTeX）等结构，并按文件内容而非扩展名识别格式。针对不可信上传提供进程隔离、内存/时间限制与字符预算控制。自带 CLI，并配有 LangChain/LlamaIndex/LightRAG 加载器、MCP server 及 Dify、Open WebUI、Hermes Agent、Claude Code 插件。MIT 许可，无 GPU 与模型下载要求；图片描述需接入视觉模型。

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

- 单一 convert_file 函数支持十余种格式到 Markdown 的离线确定性转换
- 从零实现的 HWP 5.x/HWPX 解析器，面向韩文办公文档场景
- 图片/扫描页可接入 OpenAI、Claude 或 Gemini 视觉模型描述或转录
- 提供 LangChain、LlamaIndex、LightRAG、MCP 及 Dify/Open WebUI 等集成

## 适用场景

- 为 RAG 流程准备干净的 Markdown 语料
- 批量解析韩文 HWP/HWPX 报告
- 在服务端安全转换不可信的用户上传文件
- 给 Claude Code/Cursor 等 agent 接入本地文档读取能力

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3:  Turn any document into clean, LLM-ready Markdown.
> L45: - **At home in Python.** One `pip install` and one function. There are loaders for LangChain, LlamaIndex and
> L141: opendockit-mcp --root ~/Documents     # MCP server: Claude, Cursor and other agents read your documents as Markdow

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `4da81d865c95` · [字段定义](../../DATASET.md)*
