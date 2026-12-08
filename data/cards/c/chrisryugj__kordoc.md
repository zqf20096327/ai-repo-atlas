# chrisryugj/kordoc

⭐ 3,249 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/chrisryugj/kordoc) · [官网](https://pubax.org/kordoc/) · 个人维护

**为 AI 提供韩国公文读写：HWP/HWPX/PDF 等转 Markdown 并回写**

面向韩国公文场景的文档解析与生成工具：读取 HWP 3.x/5.x、HWPX、HWPML、PDF、Office 文档与扫描图片，输出 Markdown、结构化 IR、RAG chunks；反向将 Markdown 写为 HWPX/HWP 公文，支持表格结构解析、本地 OCR（含手写）、格式保留补丁、表单填充、新旧对照、公共用语校验与个人信息遮罩。以 Node.js 库、CLI、HTTP API、MCP 服务器与 Python/Java SDK 形式提供，注册于官方 MCP Registry，README 附固定语料库的基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HWP·HWPX·PDF·Office·扫描图 → Markdown/IR/RAG chunks，Markdown → HWPX·HWP
- 本地 OCR（含手写识别、逐行坐标与备选输出），离线模式 KORDOC_OFFLINE=1 无需 API key
- MCP 服务器提供 23 个工具，npx setup 自动注册到 Claude Desktop/Cursor 等客户端
- 表单字段填充、格式保留补丁、新旧对照与 AI 文体校验等公文工作流

## 适用场景

- 让 Claude/Cursor 等 AI 直接读取 HWP、PDF、Excel 公文
- 批量将公文转换为 Markdown 做 RAG 索引
- 按机构模板批量填写表单并生成 HWPX 公文
- 断网内网环境下的本地文档解析与 OCR

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L13: 한국 공문서를 AI가 읽고 쓸 수 있게 합니다. HWP 3.x·5.x, HWPX, HWPML, PDF, XLS·XLSX, DOCX, PPTX, 이미지(PNG·JPG·WebP·TIFF·GIF·BMP·AVIF·
> L95: - **읽기**: 문서 → Markdown·IR·쪽별 본문·RAG 청크, 로컬 OCR(손글씨 인식 포함), 그림 속 QR 값(`--qr-codes`), 그림 형식 통일(`--image-format png|w
> L147: **Q. Claude·Cursor 같은 AI가 한글 문서를 읽게 하려면?**

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/kordoc 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2908 --> 3280
    line [2939, 2958, 2966, 2975, 2991, 2994, 2995, 3013, 3022, 3038, 3051, 3066, 3084, 3106, 3115, 3132, 3147, 3156, 3161, 3169, 3188, 3210, 3222, 3226, 3240, 3249, 3249]
```

2026-11-08 2,939 → 2026-12-08 3,249（+310）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `9a82f4b588ae` · [字段定义](../../DATASET.md)*
