# hyeonsang010716/OpenDocKit

⭐ 111 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/hyeonsang010716/OpenDocKit) · [官网](https://pypi.org/project/opendockit/) · 个人维护

**为 LLM 应用准备 Markdown 的多格式文档转换库**

一个 Python 文档转换库，将 PDF、Office、HWP/HWPX、ODF、RTF、EPUB、HTML、邮件和图片转为 Markdown，保留合并单元格、多栏 PDF、公式（转 LaTeX）等结构。按内容而非扩展名识别文件格式，IsolatedConverter 在独立进程并以内存/时间限额运行文件以处理不可信上传。核心转换离线、无需 GPU 与模型下载；图片描述与 PDF 表格修正为可选功能，需接入 OpenAI/Anthropic/Gemini 视觉模型。提供 CLI、MCP server 及 LangChain/LlamaIndex/LightRAG 等加载器。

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

- 支持 HWP 5.x/HWPX 自研解析与 CP949 检测等韩文文档处理
- IsolatedConverter 以独立 worker 进程、内存与时间限额运行每个文件
- 可选视觉模型描述图片、转录扫描页并修正 PDF 表格/标题
- 提供 MCP server、CLI 与 LangChain/LlamaIndex/LightRAG/Langflow/Open WebUI/Dify 集成

## 适用场景

- 把上传的各类文档转成 Markdown 供 LLM 检索与问答
- 读取韩文 HWP/HWPX 公文中的表格与公式
- 给 agent 配置文档读取的 MCP server 或插件
- 批量安全解析不可信上传文件并控制字符预算

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5:  One Python function. No GPU, no model to download, MIT licensed.
> L46: - **Pictures read by the model you choose.** Pictures, charts and scanned pages are extracted and filtered. Plug in
> L50: - **At home in Python.** One `pip install` and one function. There are loaders for LangChain, LlamaIndex and

## 星数曲线

```mermaid
xychart-beta
    title "hyeonsang010716/OpenDocKit 星数(近 20 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 9 --> 106
    line [17, 37, 42, 43, 47, 49, 54, 55, 59, 65, 69, 71, 72, 73, 74, 77, 79, 80, 88, 98]
```

2026-11-20 17 → 2026-12-19 98（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d228c2bb68a6` · [字段定义](../../DATASET.md)*
