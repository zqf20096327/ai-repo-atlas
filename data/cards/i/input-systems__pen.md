# input-systems/pen

⭐ 52 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/input-systems/pen) · [官网](https://www.npmjs.com/package/@input/pen) · 组织维护

**面向人与 AI 协同写作应用的块级富文本编辑器 SDK**

Pen 是无头（headless）块级富文本编辑器 SDK，文档模型基于 Yjs CRDT，键盘输入、粘贴、AI 改写与远程协作者均通过统一的 DocumentOp 写入管道，并带 origin 标注以支持撤销、审阅与作者归属。AI 修改默认以 tracked suggestion 形式落入文档，可逐条接受或拒绝；AI 调用由宿主自备（不捆绑 provider SDK、不保存 API key）。提供 React、Vue、Vanilla DOM 绑定与无 DOM 的 Node 运行时，安装依赖 pnpm/npm 与 peer 包 yjs。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一写入路径：人工与 AI 编辑同走 apply(ops) 管道并带 origin 归属
- 文档自始为 Yjs CRDT，协作仅需 presence 与网络 provider
- aiExtension 接受宿主提供的 ModelAdapter，AI 编辑默认为可审阅的 tracked suggestions
- 支持 Node 无 DOM 运行与 HTML/Markdown/JSON/XML 导入导出

## 适用场景

- 为文档类应用构建人机共编的编辑器
- 让 agent 在服务端通过 API 编辑文档
- 多人实时协作编辑场景

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9: **Pen is a block-native rich text editor SDK** for applications where people and AI write in the same document. The 
> L17: **AI is a writer, not a plugin.** Origins record who wrote each change, so a model can stream into the document, la

## 星数曲线

```mermaid
xychart-beta
    title "input-systems/pen 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-18", "2026-11-25", "2026-11-26", "2026-12-06"]
    y-axis "stars" 45 --> 53
    line [46, 49, 50, 51, 52, 52]
```

2026-11-06 46 → 2026-12-06 52（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b1a2770ec0b6` · [字段定义](../../DATASET.md)*
