# chrisryugj/kordoc

⭐ 3,351 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/chrisryugj/kordoc) · [官网](https://pubax.org/kordoc/) · 个人维护

**让 AI 读写韩国公文：HWP/HWPX/PDF 等转 Markdown 的库与 MCP 服务器**

面向韩国公文场景的文档处理工具：将 HWP 3.x/5.x、HWPX、HWPML、PDF、Office 文档及扫描图片解析为 Markdown、结构化数据、分页正文与 RAG chunk（含本地 OCR、QR 读取、图表提取）；并将 Markdown 写回 HWPX/HWP 公文，支持格式保留补丁、模板填空、新旧对照与公文校对。以 npm 库、CLI、HTTP API、Java/Python SDK 与 MCP 服务器（23 个工具）形式提供，可注册到 Claude Desktop、Codex 等客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 HWP/HWPX/PDF/Office/扫描图并输出 Markdown、IR、RAG chunk
- Markdown 生成 HWPX/HWP 公文，支持格式保留补丁与模板填空
- 本地 OCR 含手写识别，离线模式 KORDOC_OFFLINE=1 无需 API key
- MCP 服务器提供 23 个工具，支持 Claude 插件目录与 Codex 技能安装

## 适用场景

- 把机关的 HWP/PDF 公文批量转成 Markdown 供 RAG 检索
- 让 Claude/Cursor 通过 MCP 直接读取和填写韩文公文模板
- 封闭内网环境下本地 OCR 解析文档
- 按机构既有格式生成新公文并做新旧版本对照

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L13: 한국 공문서를 AI가 읽고 쓸 수 있게 합니다. HWP 3.x·5.x, HWPX, HWPML, PDF, XLS·XLSX, DOCX, PPT·PPTX, ODT, 이미지(PNG·JPG·WebP·TIFF·GIF·
> L53: 클라이언트를 다시 시작하면 파싱·비교·생성·검수·렌더 등 **23개 도구**를 씁니다. 등록이 안 되면 수동 MCP 등록과 설치 문제 해결을 보세요.

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/kordoc 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 3007 --> 3382
    line [3038, 3051, 3066, 3084, 3106, 3115, 3132, 3147, 3156, 3161, 3169, 3188, 3210, 3222, 3226, 3240, 3249, 3274, 3291, 3300, 3305, 3310, 3317, 3338, 3341, 3351]
```

2026-11-19 3,038 → 2026-12-18 3,351（+313）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c44eae3f4e4e` · [字段定义](../../DATASET.md)*
