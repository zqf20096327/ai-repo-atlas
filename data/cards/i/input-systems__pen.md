# input-systems/pen

⭐ 52 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/input-systems/pen) · [官网](https://www.npmjs.com/package/@input/pen) · 组织维护

**给开发者用的富文本编辑器 SDK，支持人类与 AI Agent 协同写作**

Pen 是一个 block-native 富文本编辑器 SDK，运行时 headless，文档模型基于 Yjs CRDT，从首次输入即支持多人协作。所有修改（键盘输入、粘贴、AI 改写、远端同步）统一为 DocumentOp 走同一 apply 管道，origins 记录每处修改作者，AI 改写默认以 tracked suggestions 形式落地，可逐条接受或拒绝。提供 React/Vue/原生 DOM/React Native(iOS) 绑定，以及可在 Node 中运行的无 DOM 模式。AI 通过 aiExtension 接入，需用户提供 ModelAdapter，包内不含 provider SDK 也不持有 API key。以多个 npm 包形式发布。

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

- 文档从首次输入即为 Yjs CRDT，多人协作只增加 presence 与传输层
- AI 改写以 tracked suggestions 落地，与人类编辑共用 undo/review/归因管道
- headless 运行时可在 Node 中运行，支持 agent 工作流与服务端生成
- HTML/Markdown/JSON/XML 导入导出，HTML 输入经消毒处理

## 适用场景

- 为应用搭建人类与 AI 协同编辑的文档编辑器
- 构建多人实时协作的富文本场景
- 在服务端或 agent 管道中以 API 方式操作文档

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9: **Pen is a block-native rich text editor SDK** for applications where people and AI write in the same document. The 
> L124: `aiExtension` needs one thing from you: a `ModelAdapter` that streams events. Pen bundles no provider SDK and hold
> L133: By default AI edits land as tracked suggestions for a review UI; `mutationPreference: "direct"` applies them immed

## 星数曲线

```mermaid
xychart-beta
    title "input-systems/pen 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-11-26", "2026-12-18"]
    y-axis "stars" 49 --> 53
    line [50, 51, 52, 52]
```

2026-11-19 50 → 2026-12-18 52（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ec2ad2287bd8` · [字段定义](../../DATASET.md)*
