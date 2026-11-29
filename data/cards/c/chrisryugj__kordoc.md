# chrisryugj/kordoc

⭐ 3,161 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/chrisryugj/kordoc) · [官网](https://pubax.org/kordoc/) · 个人维护

**让 AI 读写韩式公文的文档转换库：HWP/HWPX/PDF/扫描件转 Markdown**

面向韩国公文场景的文档处理工具：将 HWP 3.x/5.x、HWPX、HWPML、PDF、Office 文档及扫描图片解析为 Markdown 与结构化数据，并将 Markdown 写回 HWPX/HWP 公文，另提供样式填充、新旧对照、保留版式的补丁编辑、RAG 分块输出与本地 OCR（含手写识别、可选模型）。以 JavaScript/TypeScript 库、CLI、HTTP API、Python/Java SDK 与 MCP 服务器形式提供，可离线运行（KORDOC_OFFLINE=1），支持 gVisor 沙箱。要求 Node.js 20 以上。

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

- HWP 5.x 与 HWPX 双向转换，保留字体、表格、公式、页眉等格式属性
- 本地 OCR（无需 API key），扫描件自动启用，支持手写识别与逐行坐标输出
- 22 个 MCP 工具接入 Claude Desktop/Claude Code/Cursor 等客户端
- RAG 索引用分块输出（--format chunks）与个人信息掩码

## 适用场景

- 批量把机关的 HWP/HWPX/PDF 公文转成 Markdown 供 AI 读取
- 给 RAG 系统生成带标题路径的结构化文档分块
- 按机关模板批量填充公文表单并生成 HWPX
- 在断网内网环境中离线解析文档与 OCR

## 场景标签

`RAG` `OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: 한국 공문서를 AI가 읽고 쓸 수 있게 합니다. HWP 3.x·5.x, HWPX, HWPML, PDF, XLS·XLSX, DOCX, PPTX, 이미지(PNG·JPG·WebP·TIFF·GIF·BMP·AVIF·
> L45: |Claude Desktop·Claude Code·Cursor·Codex 등|`npx -y kordoc setup`: 설치된 클라이언트를 찾아 MCP를 등록합니다|

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/kordoc 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 2683 --> 3204
    line [2786, 2808, 2826, 2832, 2851, 2873, 2882, 2726, 2939, 2958, 2966, 2975, 2991, 2994, 2995, 3013, 3022, 3038, 3051, 3066, 3084, 3106, 3115, 3132, 3147, 3156, 3161]
```

2026-10-27 2,786 → 2026-11-29 3,161（+375）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `621f77f1b97c` · [字段定义](../../DATASET.md)*
