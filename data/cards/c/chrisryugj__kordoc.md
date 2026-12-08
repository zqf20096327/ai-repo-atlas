# chrisryugj/kordoc

⭐ 3,274 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/chrisryugj/kordoc) · [官网](https://pubax.org/kordoc/) · 个人维护

**让 AI 读取并生成韩国公文：HWP/HWPX/PDF 等转 Markdown 的库/CLI/MCP**

面向韩国公文场景的文档转换工具，以 Node.js 库、CLI、HTTP API 和 MCP 服务器四种形式提供。读取 HWP 3.x/5.x、HWPX、PDF、Office、图片等格式并输出 Markdown、结构化数据与 RAG 分块，扫描件自动启用本地 OCR；同时支持 Markdown 生成 HWPX/HWP 公文、格式保留补丁、表单填充、新旧对照与校对。宣称无需 한컴오피스（Hancom Office），提供封闭网络（内网）模式与 gVisor 沙箱选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HWP/HWPX/PDF/Office/图片解析为 Markdown、IR 与 RAG chunks
- Markdown 生成 HWPX/HWP 公文，支持格式保留补丁与表单填充
- 本地 OCR（含手写识别），无 API key，支持内网模式 KORDOC_OFFLINE
- MCP 服务器提供 23 个工具，支持 Claude Desktop/Code、Cursor、Codex 等客户端

## 适用场景

- 把批量 HWP/HWPX/PDF 公文转成 Markdown 供 LLM 使用
- 为 RAG 索引生成带标题路径的结构化 chunks
- 让 Claude/Cursor 等 AI 通过 MCP 读取、比较、填充公文
- 在无法访问外网的内网环境中本地解析与 OCR

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: 한국 공문서를 AI가 읽고 쓸 수 있게 합니다. HWP 3.x·5.x, HWPX, HWPML, PDF, XLS·XLSX, DOCX, PPTX, ODT, 이미지(PNG·JPG·WebP·TIFF·GIF·BMP·
> L45: |Claude Desktop·Claude Code·Cursor·Codex 등|`npx -y kordoc setup`: 설치된 클라이언트를 찾아 MCP를 등록합니다|
> L97: - **작성**: Markdown → HWPX·HWP(HWP는 `npm install @rhwp/core` 뒤 `-o 문서.hwp`), 공문서 프리셋·부서 서식 견본(`--template`)·보고서 PDF 

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/kordoc 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2908 --> 3280
    line [2939, 2958, 2966, 2975, 2991, 2994, 2995, 3013, 3022, 3038, 3051, 3066, 3084, 3106, 3115, 3132, 3147, 3156, 3161, 3169, 3188, 3210, 3222, 3226, 3240, 3249, 3249]
```

2026-11-08 2,939 → 2026-12-08 3,249（+310）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `83360130291a` · [字段定义](../../DATASET.md)*
