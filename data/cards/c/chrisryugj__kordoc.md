# chrisryugj/kordoc

⭐ 3,381 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/chrisryugj/kordoc) · [官网](https://pubax.org/kordoc/) · 个人维护

**让 AI 读取与生成韩国公务文档的库/CLI/MCP 服务器**

以 npm 包形式提供的文档转换工具：将 HWP 3.x/5.x、HWPX、HWPML、PDF、Office 文档及扫描图片解析为 Markdown 与结构化数据（含 RAG 分块输出），并将 Markdown 生成 HWPX/HWP 文档；支持表单填写、新旧文对照比较、保留格式的补丁编辑、公文模板、隐私掩码与 lint 检查。经库、CLI、HTTP API、MCP 服务器及 Java/Python SDK 使用；OCR 本地运行无需 API key，KORDOC_OFFLINE=1 支持断网环境。需 Node.js 20 以上，维护者为韩国地方公务员。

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

- 读取 HWP·HWPX·PDF·Office·扫描图片并输出 Markdown/IR/RAG 分块，OCR 本地运行
- Markdown 生成 HWPX·HWP，含公文模板、表单填写、盖章与保留格式的补丁编辑
- MCP 服务器提供 23 个工具，可一键注册至 Claude Desktop·Claude Code·Cursor·Codex 等客户端
- 附固定语料验证结果：HWPX 表格结构一致性 10,344/10,344，PDF 文本字符召回率 99.887%

## 适用场景

- 让 Claude/Cursor 等 AI 客户端通过 MCP 直接读取 HWP·PDF·Excel 公文
- 将公文扫描件或 HWP 文档批量转为 Markdown 供 RAG 检索
- 按机构格式模板批量填写表单、生成公文并保留格式编辑

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: 한국 공문서를 AI가 읽고 쓸 수 있게 합니다. HWP 3.x·5.x, HWPX, HWPML, PDF, XLS·XLSX, DOCX, PPT·PPTX, ODT, 이미지(PNG·JPG·WebP·TIFF·GIF·
> L45: |Claude Desktop·Claude Code·Cursor·Codex 등|`npx -y kordoc@latest setup`: 설치된 클라이언트를 찾아 MCP를 등록합니다|
> L53: 클라이언트를 다시 시작하면 파싱·비교·생성·검수·렌더 등 **23개 도구**를 씁니다. 등록이 안 되면 수동 MCP 등록과 설치 문제 해결을 보세요.

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/kordoc 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3089 --> 3407
    line [3115, 3132, 3147, 3156, 3161, 3169, 3188, 3210, 3222, 3226, 3240, 3249, 3274, 3291, 3300, 3305, 3310, 3317, 3338, 3341, 3351, 3357, 3360, 3363, 3369, 3375, 3381]
```

2026-11-25 3,115 → 2026-12-24 3,381（+266）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6e54d45f5d31` · [字段定义](../../DATASET.md)*
