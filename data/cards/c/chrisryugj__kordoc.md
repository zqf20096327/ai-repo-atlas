# chrisryugj/kordoc

⭐ 3,305 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/chrisryugj/kordoc) · [官网](https://pubax.org/kordoc/) · 个人维护

**让 AI 读取和生成韩国公文：HWP/HWPX/PDF 等转 Markdown 的库·CLI·MCP 服务器**

面向韩国公文格式的文档处理工具：将 HWP 3.x/5.x、HWPX、HWPML、PDF、XLS/DOCX/PPTX、ODT 及扫描图片解析为 Markdown 与结构化数据，并将 Markdown 生成 HWPX/HWP 公文，支持格式填充、新旧对照、保留版式的补丁编辑、本地 OCR（含手写）、RAG 分块输出、个人隐私脱敏与公文文体检查。提供库、CLI、HTTP API、MCP 服务器及 Python/Java SDK 共 23 个 MCP 工具，离线环境可用 KORDOC_OFFLINE=1 运行。需 Node.js 20 以上，MIT 许可。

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

- 解析 HWP·HWPX·PDF·Office·扫描图片为 Markdown/结构化数据，扫描件自动启用 OCR
- Markdown 生成 HWPX·HWP 公文，支持字段填充、印章落款与保留版式补丁
- 以库·CLI·HTTP API·MCP 服务器提供，npx -y kordoc setup 自动注册到已装 MCP 客户端
- 支持 KORDOC_OFFLINE=1 离线运行与 gVisor 沙箱，OCR 本地 CPU 执行无需 API key

## 适用场景

- 把单位积压的 HWP/HWPX 公文批量转成 Markdown 供 AI 或 RAG 检索
- 让 Claude/Cursor 等 AI 直接读取公文、对比差异、填充表单
- 按机构模板批量生成新公文并保留原有版式

## 场景标签

`RAG` `OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: 한국 공문서를 AI가 읽고 쓸 수 있게 합니다. HWP 3.x·5.x, HWPX, HWPML, PDF, XLS·XLSX, DOCX, PPTX, ODT, 이미지(PNG·JPG·WebP·TIFF·GIF·BMP·
> L41: ### AI 에이전트에 연결
> L45: |Claude Desktop·Claude Code·Cursor·Codex 등|`npx -y kordoc setup`: 설치된 클라이언트를 찾아 MCP를 등록합니다|

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/kordoc 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2961 --> 3330
    line [2991, 2994, 2995, 3013, 3022, 3038, 3051, 3066, 3084, 3106, 3115, 3132, 3147, 3156, 3161, 3169, 3188, 3210, 3222, 3226, 3240, 3249, 3274, 3291, 3300]
```

2026-11-13 2,991 → 2026-12-12 3,300（+309）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `62a1f79fda59` · [字段定义](../../DATASET.md)*
