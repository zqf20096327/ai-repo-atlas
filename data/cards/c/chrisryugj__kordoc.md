# chrisryugj/kordoc

⭐ 3,226 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/chrisryugj/kordoc) · [官网](https://pubax.org/kordoc/) · 个人维护

**让 AI 读取与生成韩国公务文书（HWP/HWPX/PDF/Office/扫描件）的工具**

以库、CLI、HTTP API、MCP 服务器四种形式提供的韩国公务文书处理工具：读取 HWP 3.x/5.x、HWPX、HWPML、PDF、XLS/XLSX、DOCX、PPTX 及多种图片格式并输出 Markdown、IR、RAG chunk 等结构化结果，同时支持 Markdown 生成 HWPX/HWP 文档、格式保留补丁、表单填写、新旧对照与公文校对。内置本地 OCR（含手写识别，无需 API key，支持 KORDOC_OFFLINE=1 离线模式），要求 Node.js 20+，通过 npx 或 npm 安装，另有 Python/Java SDK。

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

- 读取 HWP/HWPX/PDF/Office/扫描图片并输出 Markdown、IR、RAG chunk
- Markdown 生成 HWPX/HWP、格式保留补丁、表单填写与新旧对照
- 本地 OCR（含手写识别）离线可用，无需 API key
- 以库、CLI、HTTP API、MCP 服务器（23 个工具）形式提供，附 Python/Java SDK

## 适用场景

- 把机构里的 HWP/PDF 公文批量转成 Markdown 供 AI 阅读
- 让 Claude/Cursor 等 MCP 客户端直接读取并填写韩文公务表单
- 为 RAG 索引生成带标题路径的结构化文档块
- 在无外网的封闭内网环境离线解析公文与扫描件

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L13: 한국 공문서를 AI가 읽고 쓸 수 있게 합니다. HWP 3.x·5.x, HWPX, HWPML, PDF, XLS·XLSX, DOCX, PPTX, 이미지(PNG·JPG·WebP·TIFF·GIF·BMP·AVIF·
> L81: - **읽기**: 문서 → Markdown·IR·쪽별 본문·RAG 청크, 로컬 OCR(손글씨 인식 포함), 그림 속 QR 값(`--qr-codes`), 그림 형식 통일(`--image-format png|w
> L133: **Q. Claude·Cursor 같은 AI가 한글 문서를 읽게 하려면?**

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/kordoc 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 2676 --> 3276
    line [2882, 2726, 2939, 2958, 2966, 2975, 2991, 2994, 2995, 3013, 3022, 3038, 3051, 3066, 3084, 3106, 3115, 3132, 3147, 3156, 3161, 3169, 3188, 3210, 3222, 3226]
```

2026-11-02 2,882 → 2026-12-05 3,226（+344）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d3ec50fd8aa5` · [字段定义](../../DATASET.md)*
