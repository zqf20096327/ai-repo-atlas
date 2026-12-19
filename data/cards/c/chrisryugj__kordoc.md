# chrisryugj/kordoc

⭐ 3,357 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/chrisryugj/kordoc) · [官网](https://pubax.org/kordoc/) · 个人维护

**让 AI 读写韩国公文：HWP/HWPX/PDF 等转 Markdown**

面向韩国公文的文档处理工具：读取 HWP 3.x/5.x、HWPX、PDF、Office、图片（扫描件自动 OCR）转为 Markdown、IR 与 RAG 分块，并将 Markdown 写回 HWPX/HWP 公文；支持样式保留编辑、表单填充、新旧对照、HWP↔HWPX 格式转换与个人隐私掩码。以库、CLI、HTTP API、MCP 服务器四种形态提供，可注册到 Claude Desktop/Claude Code/Cursor 等 AI 客户端，公开 23 个 MCP 工具。离线模式 KORDOC_OFFLINE=1 可屏蔽外部通信。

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

- 读取 HWP/HWPX/PDF/Office/扫描图片为 Markdown、IR 与 RAG 分块（--format chunks）
- Markdown 写回 HWPX/HWP，含公文预设、模板、目录页码、表单填充与盖章
- 本地 OCR（含手写识别）、图表转表格、QR 值提取，无需 API key
- MCP 服务器 23 个工具，一条 setup 命令注册到已装的 AI 客户端

## 适用场景

- 让 Claude/Cursor 等 AI 直接读取和填写 HWP 公文
- 把机构 HWP/HWPX/PDF 批量转为 Markdown 做 RAG 索引
- 公文表单批量填充与新旧版本对照
- 封闭网络环境下离线解析公文（本地 OCR）

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: 한국 공문서를 AI가 읽고 쓸 수 있게 합니다. HWP 3.x·5.x, HWPX, HWPML, PDF, XLS·XLSX, DOCX, PPT·PPTX, ODT, 이미지(PNG·JPG·WebP·TIFF·GIF·
> L45: |Claude Desktop·Claude Code·Cursor·Codex 등|`npx -y kordoc@latest setup`: 설치된 클라이언트를 찾아 MCP를 등록합니다|
> L95: - **읽기**: 문서 → Markdown·IR·쪽별 본문·RAG 청크, 로컬 OCR(손글씨 인식 포함), 그림 속 QR 값(`--qr-codes`), 그림 형식 통일(`--image-format png|w

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/kordoc 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3021 --> 3387
    line [3051, 3066, 3084, 3106, 3115, 3132, 3147, 3156, 3161, 3169, 3188, 3210, 3222, 3226, 3240, 3249, 3274, 3291, 3300, 3305, 3310, 3317, 3338, 3341, 3351, 3357]
```

2026-11-20 3,051 → 2026-12-19 3,357（+306）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8dad67f52424` · [字段定义](../../DATASET.md)*
