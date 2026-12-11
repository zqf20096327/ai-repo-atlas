# chrisryugj/kordoc

⭐ 3,291 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/chrisryugj/kordoc) · [官网](https://pubax.org/kordoc/) · 个人维护

**让 AI 读写韩式公文：HWP/HWPX/PDF 等转 Markdown 与回写**

面向韩国公共文档的转换与处理工具包：将 HWP 3.x/5.x、HWPX、HWPML、PDF、XLS/DOCX/PPTX/ODT 及扫描图片解析为 Markdown、结构化数据与 RAG 分块，并把 Markdown 写回 HWPX/HWP。以 npm 库、CLI、HTTP API、MCP 服务器四种形态提供，覆盖表格结构还原、本地 OCR（含手写识别）、表单填充、新旧对照、格式保留补丁、个人敏感信息掩码、离线/封闭网运行等。作者为 7 年处理 HWP 文件的韩国地方公务员，附固定语料集的基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 HWP·HWPX·PDF·Office·扫描图并输出 Markdown、IR、RAG 分块
- Markdown 回写 HWPX/HWP，支持格式保留补丁与机构样式包（.kpack）
- 本地 OCR（手写识别、行级坐标、可选模型），无 API key 可离线运行
- MCP 服务器提供 23 个工具，支持 Claude Desktop/Code、Cursor、Codex 等接入

## 适用场景

- 把公家单位积压的 HWP/PDF 文档批量转成 Markdown 供 RAG 索引
- 让 Claude/Cursor 这类 AI 直接读取和比对韩文公文
- 按模板批量填表、生成标准呈批文并做新旧对照
- 封闭网环境下本地解析与 OCR，不外传数据

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: 한국 공문서를 AI가 읽고 쓸 수 있게 합니다. HWP 3.x·5.x, HWPX, HWPML, PDF, XLS·XLSX, DOCX, PPTX, ODT, 이미지(PNG·JPG·WebP·TIFF·GIF·BMP·
> L45: |Claude Desktop·Claude Code·Cursor·Codex 등|`npx -y kordoc setup`: 설치된 클라이언트를 찾아 MCP를 등록합니다|

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/kordoc 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2944 --> 3322
    line [2975, 2991, 2994, 2995, 3013, 3022, 3038, 3051, 3066, 3084, 3106, 3115, 3132, 3147, 3156, 3161, 3169, 3188, 3210, 3222, 3226, 3240, 3249, 3274, 3291, 3291]
```

2026-11-12 2,975 → 2026-12-11 3,291（+316）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a946533b13c1` · [字段定义](../../DATASET.md)*
