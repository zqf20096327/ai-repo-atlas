# JSv4/Docxodus

⭐ 134 · C# · MIT · 推送 2026-12-23 · [GitHub](https://github.com/JSv4/Docxodus) · [官网](https://jsv4.github.io/Docxodus/) · 组织维护

**面向开发者的 .docx 结构化引擎：渲染、编辑、比较与修订标记**

一个结构感知的 OOXML 引擎，读取 Word 文档、无损写回，并以多种形态暴露同一引擎：.NET 库、浏览器 WebAssembly 模块、npm/TypeScript 包、Python 客户端、MCP 服务器和三个 CLI 工具。核心能力包括生成原生 Word tracked-changes 修订标记的文档比较（docx diff/redline）、保留法律编号与脚注的 DOCX→HTML 渲染、带稳定块级锚点 id 的 markdown 投影，以及有状态的锚点寻址编辑会话与浏览器内编辑器。文档以 NVCA 风险投资法律文书为示例场景，属于开源法律工具栈的一部分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文档比较输出原生 Word tracked-changes 标记（w:ins/w:del/moveFrom 等），可在 Word 中接受/拒绝
- markdown 投影中每个块携带内容派生的稳定锚点 id，跨渲染 DOM、diff、编辑目标共享
- 同一 OOXML 引擎以 .NET/WASM/npm/Python/MCP/CLI 六种形态提供
- 支持 N-way 多审阅者合并、交付变更回执的哈希校验

## 适用场景

- 对合同等 Word 文档做可被 Word 打开接受的红线比较
- 让 AI agent 按锚点编辑 .docx 而不破坏原有格式
- 在浏览器中直接编辑 DOCX 且保存无损字节
- 为 NLP/文档分析管线导出带 token 位置的 OpenContracts 格式

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L19: It runs as a **.NET library**, a **WebAssembly module in the browser**, an **npm/TypeScript package**,
> L173: |Call tools over the Model Context Protocol|`Docxodus.McpServer` — 23 tools over stdio: open, search, edit, format
> L13: A `.docx` is a zip full of XML that only one program really understands. Docxodus is the toolkit that

## 星数曲线

```mermaid
xychart-beta
    title "JSv4/Docxodus 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 120 --> 132
    line [121, 122, 123, 124, 125, 126, 127, 128, 129, 131, 131]
```

2026-11-25 121 → 2026-12-24 131（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1448f9c22e7c` · [字段定义](../../DATASET.md)*
