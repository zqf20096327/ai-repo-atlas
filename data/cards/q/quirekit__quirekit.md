# quirekit/quirekit

⭐ 206 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/quirekit/quirekit) · [官网](https://quirekit.com) · 组织维护 · 中文 README

**面向开发者的 AI 原生文档编辑器组件生态，供嵌入自有产品**

提供可嵌入自有产品的编辑器组件集合：分页文档（DOCX/DOC）、表格（XLSX）、幻灯片（PPTX）、OFD、Markdown 与图示编辑器，底层为带 ProseMirror 语义与 Tiptap 风格扩展的编辑器核心，分页排版引擎输出到 Canvas/SVG。AI 层提供统一模型接口：agent 通过与人相同的编辑命令修改文档，每次修改先展示待审；模型由宿主应用自行接入，仓库不附带托管 AI 服务。核心包为 MIT，DOCX/表格/PPTX/OFD 等编辑器为商业组件，生产使用需购买许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent 通过编辑命令改文档，修改先审后生效（L24）
- 统一模型接口，宿主应用自带模型，无托管 AI 服务（L23, L25）
- 自研分页排版引擎，Canvas 与 SVG 输出同一布局结果（L44）
- 支持 DOCX/DOC/XLSX/PPTX/OFD/XMind 与原生 PDF 导出（L37）

## 适用场景

- 在自己的产品里嵌入可编辑 DOCX/XLSX/PPTX 的文档编辑器
- 为 AI 应用提供流式 Markdown 渲染（Incremark）
- 让 agent 通过编辑命令自动修改文档并供人工审核
- 在浏览器中编辑 OFD 文件并导出 PDF/Word

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3:  An AI-native document editor ecosystem. Paged documents, spreadsheets, slides, Markdown and diagrams to embed in yo
> L25: - **Bring your own model.** The host application connects the model; QuireKit ships no hosted AI service.

## 星数曲线

```mermaid
xychart-beta
    title "quirekit/quirekit 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 202 --> 207
    line [203, 204, 205, 206, 206]
```

2026-12-21 203 → 2027-01-02 206（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `334ac0be8424` · [字段定义](../../DATASET.md)*
