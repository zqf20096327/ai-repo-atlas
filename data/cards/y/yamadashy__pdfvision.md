# yamadashy/pdfvision

⭐ 27 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/yamadashy/pdfvision) · [官网](https://pdfvision.dev) · 个人维护

**给 AI agent 读 PDF 的 CLI/MCP 工具：逐页报告提取质量**

以 CLI、MCP server 和 TypeScript 库三种形式提供，从 PDF 提取文本、布局与页面图像供 AI agent 使用；核心机制是逐页质量报告——扫描页、字体映射损坏、阅读顺序错乱等失败会被标记并给出下一步建议（OCR 或渲染给视觉模型）。支持页面选择、文档地图、区域裁剪渲染，输出 markdown/json/xml/toon 格式。警告为启发式且不检测提示注入，README 要求把 PDF 内容视为不可信输入。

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

- 逐页质量报告与警告目录：扫描页/乱码/阅读顺序问题被显式标记并给出后续操作
- 提供 read_pdf/search_pdf/render_pdf 三个 MCP 工具，响应带预算与截断后续调用
- --render-region 裁剪单个图表区域供视觉模型读取
- 内置 SKILL.md agent skill，可安装到 Claude Code/Codex/Cursor 会话

## 适用场景

- 让 agent 读取学术论文并知道哪些页提取失败
- 长文档先出文档地图再按页读取，避免撑爆上下文
- 把论文中的图表区域裁剪成图片交给视觉模型

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L17: 🔍 **pdfvision** is a CLI, MCP server, and TypeScript library that extracts text, layout, and page images from PDFs 
> L119: For hosts that cannot run a shell — Claude Desktop, Cursor, Cline, Zed, n8n — pdfvision serves itself over MCP on 
> L105: pdfvision ships a bundled agent skill at `skills/pdfvision/` (a single `SKILL.md`) so a Claude Code, Codex, or Cur

## 星数曲线

```mermaid
xychart-beta
    title "yamadashy/pdfvision 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-25 27 → 2026-12-24 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c8184ec2cbb0` · [字段定义](../../DATASET.md)*
