# chrisryugj/kordoc

⭐ 3,310 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/chrisryugj/kordoc) · [官网](https://pubax.org/kordoc/) · 个人维护

**让 AI 读写韩国公文的文档转换库/CLI/MCP 服务器**

将 HWP、HWPX、HWPML、PDF、Office 文档与扫描图片解析为 Markdown、结构化数据与 RAG 分块，并把 Markdown 写回 HWPX/HWP 公文，另提供格式填充、新旧文对照、保版式编辑、校对与个人敏感信息遮蔽。以库、CLI、HTTP API、MCP 服务器及 Agent skills 形式提供，本地 OCR 离线运行，无需外部 API key。要求 Node.js 20 以上。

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

- 读取 HWP/HWPX/PDF/Office/扫描图片并输出 Markdown、IR 与 RAG 分块
- Markdown 生成 HWPX/HWP 公文，支持保版式补丁与格式填充
- 23 个 MCP 工具接入 Claude Desktop、Claude Code、Cursor、Codex 等
- 本地 OCR 支持手写识别，KORDOC_OFFLINE=1 可在封闭网络运行

## 适用场景

- 把机关的 HWP/HWPX/PDF 文档批量转成 Markdown 供 AI 读取
- 为 RAG 索引生成带标题路径的结构化分块
- 按机构模板批量填写公文格式并做新旧文对照
- 封闭网络环境下离线解析含扫描件的公文

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L13: 한국 공문서를 AI가 읽고 쓸 수 있게 합니다. HWP 3.x·5.x, HWPX, HWPML, PDF, XLS·XLSX, DOCX, PPT·PPTX, ODT, 이미지(PNG·JPG·WebP·TIFF·GIF·
> L95: - **읽기**: 문서 → Markdown·IR·쪽별 본문·RAG 청크, 로컬 OCR(손글씨 인식 포함), 그림 속 QR 값(`--qr-codes`), 그림 형식 통일(`--image-format png|w
> L145: `npx kordoc 문서.hwp -o 문서.md`를 실행합니다. 한컴오피스 없이 파일을 직접 읽으며, 여러 파일은 `npx kordoc *.hwpx -d ./output`으로 함께 바꿉니다.

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/kordoc 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 2964 --> 3341
    line [2995, 3013, 3022, 3038, 3051, 3066, 3084, 3106, 3115, 3132, 3147, 3156, 3161, 3169, 3188, 3210, 3222, 3226, 3240, 3249, 3274, 3291, 3300, 3305, 3310]
```

2026-11-15 2,995 → 2026-12-14 3,310（+315）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `1ed918166ce0` · [字段定义](../../DATASET.md)*
