# JSv4/Docxodus

⭐ 134 · C# · MIT · 推送 2026-12-27 · [GitHub](https://github.com/JSv4/Docxodus) · [官网](https://jsv4.github.io/Docxodus/) · 组织维护

**面向开发者与法律场景的 .docx 渲染、编辑、比较引擎**

Docxodus 是一个结构感知的 OOXML 引擎，读取 Word 文档并无损写回，提供 HTML 渲染、带稳定锚点 id 的 markdown 投影、有状态编辑会话、原生 Word 修订标记的比较（redline）与浏览器内编辑器。同一引擎以 .NET 库、浏览器 WASM 模块、npm/TypeScript 包、Python 客户端、MCP 服务器和三个 CLI 工具形态发布。面向开发者与法律文档工作流；npm 路径无需安装 .NET 或运行服务器。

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

- 比较两份文档并生成原生 Word 修订标记（w:ins/w:del/w:moveFrom/w:moveTo）
- markdown 投影中每个块携带内容派生的稳定锚点 id，可被 agent 定位并写回编辑
- 同一引擎覆盖 .NET、浏览器 WASM、npm/TypeScript、Python、MCP 服务器与 CLI
- MCP 服务器本地运行，安装后不发起网络调用

## 适用场景

- 法律合同比较并生成对方可在 Word 中接受/拒绝的修订文件
- 让 AI agent 通过锚点对 .docx 做定向编辑而不破坏格式
- 在浏览器中直接编辑 DOCX 并保存无损字节
- 将文档导出为 markdown/OpenContracts 格式供 NLP 流水线使用

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L19: It runs as a **.NET library**, a **WebAssembly module in the browser**, an **npm/TypeScript package**,
> L165: ## For AI agents
> L167: Docxodus is built to be driven by a model. An agent reads a document as markdown in which every

## 星数曲线

```mermaid
xychart-beta
    title "JSv4/Docxodus 星数(近 11 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-27"]
    y-axis "stars" 121 --> 135
    line [122, 123, 124, 125, 126, 127, 128, 129, 131, 134, 134]
```

2026-11-28 122 → 2026-12-27 134（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c9be6066f513` · [字段定义](../../DATASET.md)*
