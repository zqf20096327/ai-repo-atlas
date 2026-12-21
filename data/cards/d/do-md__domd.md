# do-md/domd

⭐ 598 · TypeScript · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/do-md/domd) · [官网](https://www.domd.app) · 个人维护 · 中文 README

**面向 AI 流式输出与超大文件的 React Markdown 所见即所得编辑器**

DOMD 提供 30+ KB 的 Markdown 原生编辑内核 @do-md/core-react，直接在 Markdown 上进行所见即所得编辑，支持 AI 逐 token 流式注入、2 万行大文档、段内 CRDT 无冲突离线合并、多编辑器实时同步与远程光标。内核可独立嵌入；DOMD 产品形态包含原生 macOS 应用（带 Quick Look 预览）、本地优先 Web 编辑器和供 agent 调用的 domd-cli。内核采用 GPL-3.0 加豁免条款，应用层为 MIT，商业许可另行提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 流式输出逐 chunk 注入，开放围栏/半成品表格渲染中途正确
- 段内 CRDT 无冲突合并与基于 Yjs 的实时多端同步
- 可扩展行内语法，variant 可绑定 React 组件成为活动 UI
- domd-cli 支持打开窗口、向文档流式写入与改写选区

## 适用场景

- 为 AI 聊天/生成界面提供流式 Markdown 渲染编辑区
- 本地打开和编辑超大 Markdown 文件
- 构建需要离线合并与实时协作的编辑产品
- 让 agent 把 Markdown 渲染成本地界面

## 场景标签

 · 领域:开发工具/编辑器

## 证据(README 行号)

> L6: **A WYSIWYG Markdown editor powered by a 30+ KB, from-scratch, Markdown-native engine.**
> L8: Built for fast human editing, huge Markdown files, live synchronization, and streaming AI output.
> L103: DOMD packages the kernel into a deliberately lean, local-first Markdown editor:
> L108: * **Agent-friendly CLI:** `domd-cli` can open windows, stream content into a document, and rewrite selections, mak

## 星数曲线

```mermaid
xychart-beta
    title "do-md/domd 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-28", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 591 --> 600
    line [592, 593, 594, 595, 596, 597, 599, 598]
```

2026-11-22 592 → 2026-12-21 598（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `096f8a6bf9ad` · [字段定义](../../DATASET.md)*
