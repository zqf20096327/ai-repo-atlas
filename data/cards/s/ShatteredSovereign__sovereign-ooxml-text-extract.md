# ShatteredSovereign/sovereign-ooxml-text-extract

⭐ 3 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ShatteredSovereign/sovereign-ooxml-text-extract) · [官网](https://www.npmjs.com/package/sovereign-ooxml-text-extract) · 个人维护

**给 RAG/检索管线的 Node.js OOXML 文本抽取库**

零运行时依赖的 Node.js/TypeScript 库与 CLI，从 .docx、.xlsx、.pptx（含宏格式）抽取纯文本，仅用内置 zlib 读取含文本的 XML 部分。针对不可信档案设置条目数、解压总字节等上限，边解压边计数以拦截 zip bomb；畸形档案不抛异常，XML 线性扫描。可选确定性 review 评分与结构风险标志。保留段落/行列结构，不保留样式、图片与公式。用途定位为搜索索引、文档分类与喂给语言模型的摄取环节。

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

- 零运行时依赖，仅用 Node 内置 zlib
- 边解压边计数的 zip bomb 防护与 22 项恶意输入测试
- 确定性 review 评分与结构风险标志（无 LLM/网络调用）
- npm 库 + npx CLI 双形态，输出 JSON 结构化结果

## 适用场景

- 给 LLM/RAG 管线批量抽取 Office 文档文本
- 搜索索引或文档分类前的文本预处理
- 服务端处理不可信上传文件时做安全抽取

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L10: Extract plain text from Word, Excel and PowerPoint files (`.docx`, `.xlsx`, `.pptx`) in Node.js, with no runtime de
> L12: It is meant for ingestion tasks such as search indexing, document classification and feeding text to a language mod
> L27: npm install sovereign-ooxml-text-extract

## 星数曲线

```mermaid
xychart-beta
    title "ShatteredSovereign/sovereign-ooxml-text-extract 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `089e041eddca` · [字段定义](../../DATASET.md)*
