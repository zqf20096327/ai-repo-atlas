# chrisryugj/kordoc

⭐ 3,240 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/chrisryugj/kordoc) · [官网](https://pubax.org/kordoc/) · 个人维护

**让 AI 读取与生成韩国公务文书（HWP/HWPX/PDF）的工具库**

将 HWP 3.x/5.x、HWPX、HWPML、PDF、XLSX、DOCX、PPTX 及扫描图片解析为 Markdown 与结构化数据，并将 Markdown 生成为 HWPX/HWP 公文；支持样式保留补丁、表格结构比较、表单字段填充、新旧对照、署名等。提供 Node.js 库、CLI、HTTP API（serve）与 MCP 服务器（23 个工具），可注册到 Claude Desktop/Claude Code/Codex/Cursor 等客户端，内置本地 OCR（含手写识别），离线模式下无需 API key。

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

- HWP/HWPX/PDF/Office/扫描图 → Markdown，Markdown → HWPX/HWP 双向转换
- MCP 服务器提供 23 个工具，npx setup 自动注册到已安装客户端
- 内置本地 OCR（手写识别、逐字/逐行置信度），KORDOC_OFFLINE=1 支持封闭网络
- 输出 RAG 索引用结构化分块（--format chunks）、表格 GFM 格式

## 适用场景

- 批量把公文 HWP/HWPX/PDF 转成 Markdown 供 LLM 读取
- 让 Claude/Cursor 等 AI 客户端通过 MCP 直接解析与比较韩文文档
- 为 RAG 索引生成带标题路径的文档分块
- 按机构样式模板批量填写公文表单字段

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L13: 한국 공문서를 AI가 읽고 쓸 수 있게 합니다. HWP 3.x·5.x, HWPX, HWPML, PDF, XLS·XLSX, DOCX, PPTX, 이미지(PNG·JPG·WebP·TIFF·GIF·BMP·AVIF·
> L45: |Claude Desktop·Claude Code·Cursor·Codex 등|`npx -y kordoc setup`: 설치된 클라이언트를 찾아 MCP를 등록합니다|
> L53: 클라이언트를 다시 시작하면 파싱·비교·생성·검수·렌더 등 **23개 도구**를 씁니다. 등록이 안 되면 수동 MCP 등록과 설치 문제 해결을 보세요.

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/kordoc 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 2675 --> 3291
    line [2726, 2939, 2958, 2966, 2975, 2991, 2994, 2995, 3013, 3022, 3038, 3051, 3066, 3084, 3106, 3115, 3132, 3147, 3156, 3161, 3169, 3188, 3210, 3222, 3226, 3240]
```

2026-11-06 2,726 → 2026-12-06 3,240（+514）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `0055a9c8f373` · [字段定义](../../DATASET.md)*
