# do-md/domd

⭐ 595 · TypeScript · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/do-md/domd) · [官网](https://www.domd.app) · 个人维护 · 中文 README

**面向 AI 流式输出与人工编辑的 React Markdown 所见即所得编辑器**

DOMD 包含两层：一是自研的 Markdown-native 编辑内核 @do-md/core-react（Brotli 压缩后约 30+ KB，仅依赖 React 与 Immer），支持流式 AI 输出的逐块渲染、段内无冲突离线合并（可选 Yjs CRDT 适配器）、多编辑器实时同步与远程光标、可绑定 React 组件的可扩展行内语法；二是打包内核而成的本地优先编辑器产品，提供 macOS 原生应用（Quick Look 预览）、Web 版与面向 agent 的 domd-cli。Windows 原生构建当前不支持；内核为 GPL-3.0 附加例外，商业许可需联系作者。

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

- 流式渲染：逐块摄取 AI 输出的 Markdown，半开放表格/列表中途正确渲染
- 段内无冲突离线合并与实时多编辑器同步（可选 Yjs 插件）
- 行内语法为一等扩展点，可绑定 React 组件成为活 UI
- 提供 macOS 原生应用、Web 编辑器与 agent 可调用的 domd-cli

## 适用场景

- 为 AI 聊天/写作界面嵌入流式渲染的 Markdown 输入与展示
- 在离线多设备场景下编辑并合并同一篇大型 Markdown 文档
- 让本地 agent 通过 CLI 将内容流式写入并改写文档选区
- 在产品中定义高亮、提及、评论等自定义行内语法

## 场景标签

`聊天机器人` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L87: AI models emit Markdown token by token, often splitting in the middle of syntax. The kernel ingests those streams c
> L108: * **Agent-friendly CLI:** `domd-cli` can open windows, stream content into a document, and rewrite selections, mak
> L103: DOMD packages the kernel into a deliberately lean, local-first Markdown editor:

## 星数曲线

```mermaid
xychart-beta
    title "do-md/domd 星数(近 6 点)"
    x-axis ["2026-11-15", "2026-11-18", "2026-11-23", "2026-11-28", "2026-12-09", "2026-12-14"]
    y-axis "stars" 590 --> 596
    line [591, 592, 593, 594, 595, 595]
```

2026-11-15 591 → 2026-12-14 595（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `b299300d103d` · [字段定义](../../DATASET.md)*
