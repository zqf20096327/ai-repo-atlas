# darrylschaefer/fthr

⭐ 42 · TypeScript · MIT · 推送 2026-10-31 · [GitHub](https://github.com/darrylschaefer/fthr) · [官网](https://fthr.vercel.app/) · 个人维护

**面向写作者的浏览器端文字处理工作区，可配置 AI 代理与宏**

fthr 是运行在浏览器中的可定制文字处理器，把文档库、编辑器、AI 代理与可复用宏集中在一个工作区。用户可将选中文本直接发送给 AI，在提示词中引用笔记与文档元数据，按自己的指令和模型设置配置具名代理；不带 API key 时编辑器仍可用。文档与偏好存储在浏览器 IndexedDB 中，提供 JSON 工作区导出（不含对话与检查点历史）。本地运行需 Node.js 24.x 与 npm 11.19.0，支持通过 Search/Ctrl+K 命令面板查找全部内容。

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

- 保存的代理配置：指令、模型设置、工具与审批偏好可具名保存
- 宏机制：对选中文本运行保存的提示词，每个宏可单独设置模型
- 语义与混合检索：关键词、嵌入或两者结合定位相关段落（嵌入需配置）
- 写作版本、命名检查点与版本差异对比

## 适用场景

- 在浏览器里集中管理写作文档、笔记与多版本草稿
- 为重复性写作/润色任务保存宏并一键套用到选中文本
- 配置具名写作助手，在聊天中按不同指令与模型改稿
- 本地检索文档内容、聊天记录与设置的统一入口

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L14: fthr is a customizable word processor that brings your documents, AI agents, and reusable macros into one workspace
> L41: Open **fthr.vercel.app** to start writing. AI assistance is optional; the editor works without an API key.

## 星数曲线

```mermaid
xychart-beta
    title "darrylschaefer/fthr 星数(近 4 点)"
    x-axis ["2026-10-29", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 40 --> 43
    line [42, 41, 42, 42]
```

2026-10-29 42 → 2026-12-01 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `19787dabcc3b` · [字段定义](../../DATASET.md)*
