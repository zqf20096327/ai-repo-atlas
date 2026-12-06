# hyeonsang010716/OpenDocKit

⭐ 72 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/hyeonsang010716/OpenDocKit) · [官网](https://pypi.org/project/opendockit/) · 个人维护

**为开发者把各类文档转成 LLM-ready Markdown 的解析库**

Python 库与 CLI，将 PDF、DOCX/PPTX/XLSX、HWP/HWPX、ODF、RTF、EPUB、HTML、email、图片等格式转换为带结构的 Markdown（表格合并单元格、公式转 LaTeX、图表转数据表）。默认离线确定性运行，无需 GPU 与模型调用；可选接入视觉模型描述图片。内置 IsolatedConverter 以独立 worker 进程限制内存与时间处理不可信上传。提供 LangChain/LlamaIndex loader、MCP server 及 Hermes/Claude Code/Dify/Open WebUI 插件。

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

- 从零编写的 HWP 5.x 解析器与 CP949 检测，支持韩式表格文档
- 默认离线确定性转换，无 ML 模型与 GPU，依赖均为 MIT/BSD/Apache 类许可
- IsolatedConverter 以 worker 进程隔离，限制内存/时间应对 zip 炸弹等风险
- 提供 LangChain/LlamaIndex 集成、MCP server 与 Dify/Hermes/Claude Code/Open WebUI 插件

## 适用场景

- 把 HWP/老 Office 等格式文档转成 Markdown 供 RAG 系统索引
- 在服务端安全解析用户上传的不可信文档
- 通过 MCP server 让 Claude/Cursor 等 agent 读取本地文档
- 在 Dify 工作流中为 LLM 节点准备文件内容

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3:  Turn any document into clean, LLM-ready Markdown.
> L122: ### LangChain, LlamaIndex and MCP
> L133: opendockit-mcp --root ~/Documents     # MCP server: Claude, Cursor and other agents read your documents as Markdow

## 星数曲线

```mermaid
xychart-beta
    title "hyeonsang010716/OpenDocKit 星数(近 15 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 6 --> 78
    line [12, 16, 17, 37, 42, 43, 47, 49, 54, 55, 59, 65, 69, 71, 72]
```

2026-11-15 12 → 2026-12-06 72（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `188ff5504601` · [字段定义](../../DATASET.md)*
