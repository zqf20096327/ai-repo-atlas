# chrisryugj/kordoc

⭐ 3,338 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/chrisryugj/kordoc) · [官网](https://pubax.org/kordoc/) · 个人维护

**让 AI 读写韩国公文：HWP/HWPX/PDF 等转 Markdown 与回写**

面向韩国公文场景的文档解析与生成工具包：将 HWP 3.x/5.x、HWPX、HWPML、PDF、Office、扫描图片转为 Markdown、IR、RAG 分块等结构化输出，并从 Markdown 生成 HWPX/HWP 公文，支持样式保留编辑、字段填写、新旧对照、机构样式包与公文校验。以库、CLI、HTTP API、MCP 服务器（23 个工具）形式提供，可注册到 Claude Desktop、Cursor 等客户端；离线模式下 OCR 在本地 CPU 运行、无需 API key。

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

- 读取 HWP/HWPX/PDF/Office/扫描图，输出 Markdown·IR·RAG 分块，内置本地 OCR（含手写识别）
- Markdown 生成 HWPX/HWP，支持样式保留补丁、字段/按钮框填写、公文预设与报告版式
- MCP 服务器提供 23 个工具，npx setup 自动注册到已安装的 AI 客户端
- KORDOC_OFFLINE=1 封闭网络运行，OCR 本地 CPU 无需 API key

## 适用场景

- 把机构里的 HWP/PDF/Excel 公文批量转成 Markdown 供 AI 或 RAG 索引使用
- 在 AI 客户端里让模型读取文件路径直接解析、比对、填写公文表单
- 按既有公文样式生成新文档并做新旧条文对照
- 封闭网络环境下离线解析扫描件

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: 한국 공문서를 AI가 읽고 쓸 수 있게 합니다. HWP 3.x·5.x, HWPX, HWPML, PDF, XLS·XLSX, DOCX, PPT·PPTX, ODT, 이미지(PNG·JPG·WebP·TIFF·GIF·
> L45: |Claude Desktop·Claude Code·Cursor·Codex 등|`npx -y kordoc@latest setup`: 설치된 클라이언트를 찾아 MCP를 등록합니다|

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/kordoc 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2981 --> 3370
    line [3013, 3022, 3038, 3051, 3066, 3084, 3106, 3115, 3132, 3147, 3156, 3161, 3169, 3188, 3210, 3222, 3226, 3240, 3249, 3274, 3291, 3300, 3305, 3310, 3317, 3338]
```

2026-11-17 3,013 → 2026-12-16 3,338（+325）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `3c38d3a70c45` · [字段定义](../../DATASET.md)*
