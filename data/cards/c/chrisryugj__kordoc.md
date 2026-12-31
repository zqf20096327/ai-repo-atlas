# chrisryugj/kordoc

⭐ 3,437 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/chrisryugj/kordoc) · [官网](https://pubax.org/kordoc/) · 个人维护

**让 AI 读取和生成韩式公文（HWP/HWPX/PDF/扫描件）的转换库与 MCP 服务器**

将 HWP 3.x/5.x、HWPX、PDF、Office 文档与扫描图片解析为 Markdown 和结构化数据，并从 Markdown 生成 HWPX/HWP 公文；支持格式填充、新旧对照表、版式保留补丁、本地 OCR（含手写）、RAG 分块输出与文档校对。以 JavaScript 库、CLI（npx）、HTTP API、MCP 服务器（23 个工具）及 Python/Java SDK 形式提供，可通过 ChatGPT 插件目录、Claude 插件/skills、Cursor/VS Code 注册接入；支持 KORDOC_OFFLINE=1 离线封闭网运行，MIT 许可。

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

- 读取 HWP/HWPX/PDF/Office/扫描件为 Markdown、IR 与 RAG chunks，扫描件自动启用本地 OCR
- Markdown → HWPX/HWP 生成，支持公文预设、模板与版式保留补丁编辑
- MCP 服务器提供 23 个工具，已登记官方 MCP Registry 与 ChatGPT/Claude 插件目录
- KORDOC_OFFLINE=1 封闭网运行，OCR 无需 API key

## 适用场景

- 把政府机关的 HWP/HWPX 公文批量转成 Markdown 供 AI 使用
- 在 ChatGPT/Claude 中用自然语言读取、填充、修改韩文公文
- 为 RAG 系统生成带标题路径的结构化文档分块
- 封闭网环境中离线解析含扫描件的公文

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L13: 한국 공문서를 AI가 읽고 쓸 수 있게 합니다. HWP 3.x·5.x, HWPX, HWPML, PDF, XLS·XLSX, DOCX, PPT·PPTX, ODT, 이미지(PNG·JPG·WebP·TIFF·GIF·
> L45: |별도 MCP 설치|클라이언트별 설정 안내|
> L54: 클라이언트를 다시 시작하면 파싱·비교·생성·검수·렌더 등 **23개 도구**를 씁니다. 등록이 안 되면 수동 MCP 등록과 설치 문제 해결을 보세요.

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/kordoc 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3164 --> 3461
    line [3188, 3210, 3222, 3226, 3240, 3249, 3274, 3291, 3300, 3305, 3310, 3317, 3338, 3341, 3351, 3357, 3360, 3363, 3369, 3375, 3381, 3396, 3408, 3413, 3417, 3431, 3437]
```

2026-12-02 3,188 → 2026-12-31 3,437（+249）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6ad5313d5782` · [字段定义](../../DATASET.md)*
