# chrisryugj/kordoc

⭐ 3,222 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/chrisryugj/kordoc) · [官网](https://pubax.org/kordoc/) · 个人维护

**让 AI 读写韩国公文：HWP/HWPX/PDF 等转 Markdown 并回写**

将 HWP 3.x/5.x、HWPX、PDF、Office 文档及扫描图片解析为 Markdown、结构化数据与 RAG 分块，并把 Markdown 生成回 HWPX/HWP 公文；提供格式填充、新旧对照、版式保留编辑、个人信息遮蔽与校验。以 npm 包发布，提供库、CLI、HTTP API 与含 22 个工具的 MCP 服务器，供 Claude Desktop、Claude Code、Cursor 等客户端接入；OCR 本地运行，支持 KORDOC_OFFLINE=1 离线环境。作者为韩国地方公务员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个 MCP 工具供 Claude/Cursor 等 AI 客户端调用
- HWP/HWPX/PDF/扫描图 → Markdown 与 RAG 分块，Markdown → HWPX/HWP
- 本地 OCR（含手写识别）与 KORDOC_OFFLINE=1 离线模式
- 附固定语料基准结果表与版本变更记录

## 适用场景

- 让 Claude/Cursor 直接读取 HWP、PDF、Excel 公文
- 批量将公文转为 Markdown 供 RAG 索引
- 按模板填充公文表单并进行新旧对照
- 离线/内网环境中解析公文

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: 한국 공문서를 AI가 읽고 쓸 수 있게 합니다. HWP 3.x·5.x, HWPX, HWPML, PDF, XLS·XLSX, DOCX, PPTX, 이미지(PNG·JPG·WebP·TIFF·GIF·BMP·AVIF·
> L45: |Claude Desktop·Claude Code·Cursor·Codex 등|`npx -y kordoc setup`: 설치된 클라이언트를 찾아 MCP를 등록합니다|

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/kordoc 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 2677 --> 3271
    line [2873, 2882, 2726, 2939, 2958, 2966, 2975, 2991, 2994, 2995, 3013, 3022, 3038, 3051, 3066, 3084, 3106, 3115, 3132, 3147, 3156, 3161, 3169, 3188, 3210, 3222]
```

2026-11-01 2,873 → 2026-12-04 3,222（+349）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `79f6f1741c0d` · [字段定义](../../DATASET.md)*
