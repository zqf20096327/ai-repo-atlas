# chrisryugj/kordoc

⭐ 3,417 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/chrisryugj/kordoc) · [官网](https://pubax.org/kordoc/) · 个人维护

**让 AI 读写韩国公文：HWP/HWPX/PDF/扫描件与 Markdown 互转**

面向 AI 代理的韩国公文文档转换工具：将 HWP 3.x/5.x、HWPX、HWPML、PDF、Office 文档与扫描图片解析为 Markdown、结构化数据、RAG 分块，并将 Markdown 生成为 HWPX/HWP 公文。以 JavaScript/TypeScript 库、CLI、HTTP API、MCP 服务器四种形式提供，共 23 个 MCP 工具，另有 Python/Java SDK。支持表格结构识别、本地 OCR（含手写）、格式填充、新旧对照、格式保留编辑。要求 Node.js 20 以上，经 npm 分发，MIT 许可。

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

- 解析 HWP/HWPX/PDF/Office/扫描图为 Markdown、IR 与 RAG 分块
- Markdown 生成 HWPX/HWP 公文，支持格式填充与格式保留编辑
- 本地 OCR 无需 API key，支持 KORDOC_OFFLINE=1 离线/封闭网运行
- 提供库、CLI、HTTP API、MCP 服务器及 Python/Java SDK 多种形态

## 适用场景

- 把政府机关的 HWP/HWPX 公文批量转成 Markdown 供 AI 阅读
- 为 RAG 系统生成带标题路径的结构化文档分块
- 在 ChatGPT/Claude 中安装插件或技能后，通过对话填充申请表格式、生成报告
- 封闭内网环境下离线解析公文

## 场景标签

`RAG` `OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: 한국 공문서를 AI가 읽고 쓸 수 있게 합니다. HWP 3.x·5.x, HWPX, HWPML, PDF, XLS·XLSX, DOCX, PPT·PPTX, ODT, 이미지(PNG·JPG·WebP·TIFF·GIF·
> L54: 클라이언트를 다시 시작하면 파싱·비교·생성·검수·렌더 등 **23개 도구**를 씁니다. 등록이 안 되면 수동 MCP 등록과 설치 문제 해결을 보세요.

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/kordoc 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 3145 --> 3441
    line [3169, 3188, 3210, 3222, 3226, 3240, 3249, 3274, 3291, 3300, 3305, 3310, 3317, 3338, 3341, 3351, 3357, 3360, 3363, 3369, 3375, 3381, 3396, 3408, 3413, 3417, 3417]
```

2026-11-30 3,169 → 2026-12-29 3,417（+248）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `2df95f3f78da` · [字段定义](../../DATASET.md)*
