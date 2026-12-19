# yamadashy/pdfvision

⭐ 27 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/yamadashy/pdfvision) · [官网](https://pdfvision.dev) · 个人维护

**为 AI agent 读取 PDF 的 CLI/MCP 工具，逐页报告提取质量**

pdfvision 以 CLI、MCP 服务器和 TypeScript 库三种形式运行，从 PDF 提取文本、布局与页面图像，供 AI agent 使用。核心机制是逐页质量报告：检测扫描页、字体映射损坏、阅读顺序错乱等失败情况，给出警告并指出下一步（OCR 或渲染图像交给视觉模型）。输出支持 markdown/json/xml/toon 四种格式；MCP 模式提供 read_pdf/search_pdf/render_pdf 三个工具，响应有预算限制并拒绝私网地址。README 明示警告为启发式，不检测 prompt injection。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐页提取质量报告与警告，指出具体问题与后续操作
- CLI / MCP 服务器 / TypeScript 库三种使用形式
- --render/--render-region 将页面或局部渲染为图像供视觉模型读取
- MCP 模式响应设预算上限并拒绝解析到私网/回环地址的 URL

## 适用场景

- 让 coding agent 直接读取 PDF 并感知提取失败
- 从论文中定位图表并裁剪渲染给视觉模型
- 长文档先取 --map 概览再选页细读以控制上下文

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L17: 🔍 **pdfvision** is a CLI, MCP server, and TypeScript library that extracts text, layout, and page images from PDFs 
> L119: For hosts that cannot run a shell — Claude Desktop, Cursor, Cline, Zed, n8n — pdfvision serves itself over MCP on 
> L129: It exposes **three** tools, not a flag-per-parameter mapping of the CLI:

## 星数曲线

```mermaid
xychart-beta
    title "yamadashy/pdfvision 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-20 27 → 2026-12-19 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `35f865bbca84` · [字段定义](../../DATASET.md)*
