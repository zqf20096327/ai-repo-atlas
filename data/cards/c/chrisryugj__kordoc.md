# chrisryugj/kordoc

⭐ 3,441 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/chrisryugj/kordoc) · [官网](https://pubax.org/kordoc/) · 个人维护

**让 AI 读写韩国公文：HWP/HWPX/PDF 与 Markdown 互转**

面向韩国公文场景的文档转换工具，以库、CLI、HTTP API 和 MCP 服务器四种形式提供。读取 HWP 3.x/5.x、HWPX、HWPML、PDF、Office 格式及扫描图片并输出 Markdown 与结构化数据（含本地 OCR 与 RAG 分块），同时支持 Markdown 生成 HWPX/HWP、格式填充、新旧对照与保留版式的补丁编辑。需要 Node.js 20+，支持 KORDOC_OFFLINE=1 离线运行与 gVisor 沙箱，MIT 许可。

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

- 读取 HWP/HWPX/PDF/Office/扫描图为 Markdown、IR 与 RAG 分块
- Markdown 生成 HWPX/HWP，支持公文预设、模板填充与盖章
- MCP 服务器提供 23 个工具，已上架 ChatGPT/Claude 插件目录
- KORDOC_OFFLINE=1 封闭网离线运行，OCR 无需 API key

## 适用场景

- 把 HWP/HWPX/PDF 公文批量转成 Markdown 供 RAG 检索
- 让 ChatGPT/Claude 通过插件读取并填写韩文公文模板
- 按原有版式生成新公文并做新旧文对照

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: 한국 공문서를 AI가 읽고 쓸 수 있게 합니다. HWP 3.x·5.x, HWPX, HWPML, PDF, XLS·XLSX, DOCX, PPT·PPTX, ODT, 이미지(PNG·JPG·WebP·TIFF·GIF·
> L113: - **읽기**: 문서 → Markdown·IR·쪽별 본문·RAG 청크, 로컬 OCR(손글씨 인식 포함), 그림 속 QR 값(`--qr-codes`), 그림 형식 통일(`--image-format png|

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/kordoc 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3187 --> 3464
    line [3210, 3222, 3226, 3240, 3249, 3274, 3291, 3300, 3305, 3310, 3317, 3338, 3341, 3351, 3357, 3360, 3363, 3369, 3375, 3381, 3396, 3408, 3413, 3417, 3431, 3437, 3441]
```

2026-12-03 3,210 → 2027-01-01 3,441（+231）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `43c0a4bebe39` · [字段定义](../../DATASET.md)*
