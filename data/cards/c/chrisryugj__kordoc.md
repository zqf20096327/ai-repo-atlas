# chrisryugj/kordoc

⭐ 3,222 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/chrisryugj/kordoc) · [官网](https://pubax.org/kordoc/) · 个人维护

**让 AI 读写韩国公文：HWP/HWPX/PDF 转Markdown 及回写**

面向 AI 使用场景的韩国公文处理工具：将 HWP 3.x/5.x、HWPX、PDF、Office 文档与扫描图片解析为 Markdown/结构化数据/RAG 分块，并从 Markdown 生成保留排版的 HWPX/HWP 公文；提供表单填充、新旧文对照、格式保留编辑、校对、个人信息脱敏等功能。以 npm 库、CLI、HTTP API 与 MCP 服务器形式提供，可通过 `npx -y kordoc setup` 自动注册到 Claude Desktop/Claude Code/Cursor 等客户端。OCR 在本地 CPU 运行，支持离线封闭网络模式。要求 Node.js 20 以上。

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

- HWP/HWPX/PDF/扫描图片转 Markdown，扫描件自动启用本地 OCR
- Markdown 回写 HWPX/HWP 公文，支持格式保留补丁与机构格式包（.kpack）
- MCP 服务器提供 22 个工具，可注册到 Claude/Cursor 等客户端
- `--format chunks` 输出带标题路径的 RAG 分块

## 适用场景

- 让 Claude/Cursor 等 AI 直接读取 HWP、PDF、Excel 公文
- 批量将公文转换为 Markdown 用于 RAG 索引
- 按模板批量填充表单并生成 HWPX 公文
- 封闭网络环境下离线解析公文

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: 한국 공문서를 AI가 읽고 쓸 수 있게 합니다. HWP 3.x·5.x, HWPX, HWPML, PDF, XLS·XLSX, DOCX, PPTX, 이미지(PNG·JPG·WebP·TIFF·GIF·BMP·AVIF·
> L45: |Claude Desktop·Claude Code·Cursor·Codex 등|`npx -y kordoc setup`: 설치된 클라이언트를 찾아 MCP를 등록합니다|
> L53: 클라이언트를 다시 시작하면 파싱·비교·생성·검수·렌더 등 **22개 도구**를 씁니다. 등록이 안 되면 수동 MCP 등록과 설치 문제 해결을 보세요.

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/kordoc 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 2677 --> 3271
    line [2873, 2882, 2726, 2939, 2958, 2966, 2975, 2991, 2994, 2995, 3013, 3022, 3038, 3051, 3066, 3084, 3106, 3115, 3132, 3147, 3156, 3161, 3169, 3188, 3210, 3222]
```

2026-11-01 2,873 → 2026-12-04 3,222（+349）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8f32b9997c6b` · [字段定义](../../DATASET.md)*
