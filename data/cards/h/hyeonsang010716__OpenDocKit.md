# hyeonsang010716/OpenDocKit

⭐ 152 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/hyeonsang010716/OpenDocKit) · [官网](https://pypi.org/project/opendockit/) · 个人维护 · 中文 README

**把 PDF/Office/HWP 等文档转成 LLM 可用的 Markdown 的 Python 库**

单函数式 Python 文档转换库：读取 PDF、DOCX/PPTX/XLSX、HWP/HWPX、ODF、RTF、EPUB、HTML、邮件与图片，输出结构化 Markdown，保留合并单元格、多栏、脚注、公式（转 LaTeX）等结构。自带 LangChain/LlamaIndex/LightRAG 加载器、MCP server、CLI 与 Dify/Open WebUI 插件。纯规则解析，离线且确定性，无 GPU、无模型下载；可选接入视觉模型做图片描述与 PDF 表格/标题校正。IsolatedConverter 在独立 worker 进程中限内存与时间运行。MIT 许可。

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

- 从零实现的 HWP 5.x/HWPX 解析器与 CP949 检测，面向韩式公文表格
- 按内容而非扩展名检测格式，对不可信上传有 zip 炸弹与资源上限防护
- chunks()/outline() 按页/幻灯片/表切分并带标题路径，供嵌入与检索
- 可选视觉模型：图片描述、扫描页转录、PDF 表格与标题校正（错误校正会被丢弃）

## 适用场景

- 把韩文 HWP 报告和旧 Office 文档批量转成 Markdown 入知识库
- 给 LangChain/LlamaIndex 管道提供按页带元数据的文档加载器
- 通过 MCP server 让 Claude、Cursor 等 agent 读取本地文档
- RAG 检索前按标题与表格边界做语义切分

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3:  Turn any document into clean, LLM-ready Markdown.
> L50: - **At home in Python.** One `pip install` and one function. There are loaders for LangChain, LlamaIndex and
> L62: pip install opendockit                # conversion only — never touches the network

## 星数曲线

```mermaid
xychart-beta
    title "hyeonsang010716/OpenDocKit 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 39 --> 162
    line [49, 54, 55, 59, 65, 69, 71, 72, 73, 74, 77, 79, 80, 88, 98, 111, 139, 146, 148, 149, 152, 152]
```

2026-11-27 49 → 2026-12-26 152（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `0505f32e638d` · [字段定义](../../DATASET.md)*
