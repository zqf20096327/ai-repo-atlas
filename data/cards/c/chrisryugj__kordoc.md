# chrisryugj/kordoc

⭐ 3,375 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/chrisryugj/kordoc) · [官网](https://pubax.org/kordoc/) · 个人维护

**让 AI 读写韩国公文：HWP/HWPX/PDF 转 Markdown 的库、CLI 与 MCP 服务器**

面向韩国公文场景的文档转换工具，以 npm 包形式提供库、CLI、HTTP API 与 MCP 服务器四种形态。读取 HWP 3.x/5.x、HWPX、PDF、Office 文档与扫描图片并输出 Markdown、结构化 IR 与 RAG 分块；反向将 Markdown 生成为 HWPX/HWP 公文，支持样式保留编辑、表格填充、新旧文对照、遮蔽个人信息。README 附带多组自建基准数据（表格结构一致率、OCR CER 等），作者为韩国地方公务员。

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

- HWP/HWPX/PDF/Office/扫描图 → Markdown·IR·RAG 分块，Markdown → HWPX/HWP
- 以 MCP 服务器接入 Claude Desktop、Claude Code、Cursor、Codex 等客户端，提供 23 个工具
- 本地 OCR（含手写识别）离线运行，无需 API key，支持断网环境
- 样式保留补丁、表单填充、机构样式包（.kpack）与 AI 文风检查等公文专用功能

## 适用场景

- 让 Claude/Cursor 等 AI 客户端直接读取 HWP、PDF、Excel 文件并填写表单
- 批量将公文转换为 Markdown 用于 RAG 索引
- 断网封闭网络环境下的本地文档解析与 OCR

## 场景标签

`文档解析` `RAG` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L13: 한국 공문서를 AI가 읽고 쓸 수 있게 합니다. HWP 3.x·5.x, HWPX, HWPML, PDF, XLS·XLSX, DOCX, PPT·PPTX, ODT, 이미지(PNG·JPG·WebP·TIFF·GIF·
> L45: |Claude Desktop·Claude Code·Cursor·Codex 등|`npx -y kordoc@latest setup`: 설치된 클라이언트를 찾아 MCP를 등록합니다|

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/kordoc 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3080 --> 3401
    line [3106, 3115, 3132, 3147, 3156, 3161, 3169, 3188, 3210, 3222, 3226, 3240, 3249, 3274, 3291, 3300, 3305, 3310, 3317, 3338, 3341, 3351, 3357, 3360, 3363, 3369, 3375]
```

2026-11-24 3,106 → 2026-12-23 3,375（+269）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `579eafc4d888` · [字段定义](../../DATASET.md)*
