# luisleo526/doc2mark

⭐ 53 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/luisleo526/doc2mark) · 个人维护

**把 PDF/Office/图片等文档转为 RAG 可用 Markdown 的 Python 库**

以 Python 库与 CLI 形式提供的文档转换工具，将 PDF、Word、Excel、PowerPoint、图片、HTML、邮件等转为 Markdown：合并单元格保留为内嵌 HTML 表格、多栏按序读取、页眉页脚按规则精简。扫描页可路由到 OCR（托管视觉模型或本地 Tesseract）；另有默认关闭的可选 Jev 质量判定器（TypeSafe 托管），对规则无法判定的三类情形做是/否裁决，开启后文档文本会发送给第三方。内置分节切块，面向后续 LLM/检索管道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 复杂表格保留：rowspan/colspan 以内嵌 HTML 表格写入 Markdown
- 按页信号路由 OCR：扫描页/乱码层走 OCR，好文本层保留原文
- 可选 Jev 质量判定器，默认关闭，判定结果落盘缓存
- 分节感知切块（页码范围+标题路径），按字符或 token 切分

## 适用场景

- 把存量 PDF/Office 文档批量转成 Markdown 供 RAG 检索
- 扫描件与图片中文字的 OCR 转写
- 保留合并单元格结构的表格转换

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L15: doc2mark converts PDFs, Word, Excel and PowerPoint files, images, HTML, e-mail and more into
> L25: judge is off by default and doc2mark works fully without it:
> L141: - **No ML stack to host.** Text, tables and structure are parsed locally and deterministically;

## 星数曲线

```mermaid
xychart-beta
    title "luisleo526/doc2mark 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-24"]
    y-axis "stars" 50 --> 54
    line [51, 53, 53]
```

2026-11-25 51 → 2026-12-24 53（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7873aec46882` · [字段定义](../../DATASET.md)*
