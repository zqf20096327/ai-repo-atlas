# chrisryugj/kordoc

⭐ 3,169 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/chrisryugj/kordoc) · [官网](https://pubax.org/kordoc/) · 个人维护

**让 AI 读写韩国公文：HWP/HWPX/PDF 与 Markdown 互转**

面向韩国公共文书场景的文档转换工具：将 HWP 3.x/5.x、HWPX、PDF、Office 文档与扫描图像解析为 Markdown/结构化数据/RAG 分块，并将 Markdown 生成 HWPX/HWP 公文，支持格式填充、新旧对照、格式保留编辑与个人隐私脱敏。以 npm 库、CLI、HTTP API、MCP 服务器与 Python/Java SDK 形式提供，内置本地 OCR（含手写识别），封闭网络可用（KORDOC_OFFLINE=1）。需 Node.js 20+。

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

- 22 个 MCP 工具接入 Claude Desktop/Code、Cursor 等 AI 客户端
- HWP/HWPX/PDF/扫描件转 Markdown，含本地 OCR 与表格结构读取
- Markdown 生成 HWPX/HWP，支持公文预设、格式填充与格式保留补丁
- RAG 分块输出（--format chunks）与封闭网络离线模式

## 适用场景

- 把机关的 HWP/PDF 公文批量转成 Markdown 供 AI 读取
- 让 Claude/Cursor 通过 MCP 直接解析、比对、填充公文模板
- 为 RAG 系统生成带标题路径的结构化文档分块
- 在断网的封闭网络中本地完成 OCR 与文档转换

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: 한국 공문서를 AI가 읽고 쓸 수 있게 합니다. HWP 3.x·5.x, HWPX, HWPML, PDF, XLS·XLSX, DOCX, PPTX, 이미지(PNG·JPG·WebP·TIFF·GIF·BMP·AVIF·
> L45: |Claude Desktop·Claude Code·Cursor·Codex 등|`npx -y kordoc setup`: 설치된 클라이언트를 찾아 MCP를 등록합니다|
> L139: **Q. RAG 색인용으로 쓸 수 있나요?**

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/kordoc 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 2682 --> 3213
    line [2808, 2826, 2832, 2851, 2873, 2882, 2726, 2939, 2958, 2966, 2975, 2991, 2994, 2995, 3013, 3022, 3038, 3051, 3066, 3084, 3106, 3115, 3132, 3147, 3156, 3161, 3169]
```

2026-10-28 2,808 → 2026-11-30 3,169（+361）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3adb4d36ab40` · [字段定义](../../DATASET.md)*
