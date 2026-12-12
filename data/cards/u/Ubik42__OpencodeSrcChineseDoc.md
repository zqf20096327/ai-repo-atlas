# Ubik42/OpencodeSrcChineseDoc

⭐ 26 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Ubik42/OpencodeSrcChineseDoc) · 个人维护 · 中文 README

**面向开发者的 OpenCode 源码中文逐模块导读文档**

对终端 AI 编程助手 OpenCode 的 `src` 源码做中文讲解的文档仓库：36 个模块目录各有一份 README，覆盖会话、工具、Provider、Agent、权限、MCP、ACP、LSP 等模块的职责、关键文件与代码路径，另以 PromptContent.md 追踪提示词的组装流程。面向刚接触终端 AI 工具开发的读者，附架构全景图、调用链示例、阅读顺序建议与术语表。源码为 2026 年 1 月的快照，之后未同步上游改动，且文档由 Claude Opus 4.5 生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36 个模块目录各配一份中文 README，含职责、关键文件与代码示例
- PromptContent.md 追踪系统提示词、对话历史与工具定义的拼接流程
- 给出 `opencode run` 的完整调用链与分层次目录职责表
- 提供阅读顺序建议与中英对照术语表

## 适用场景

- 想读懂 OpenCode 源码或做二次开发前建立整体架构认知
- 按模块查阅会话、工具、Provider 等机制的实现位置
- 了解提示词如何从系统提示、历史与工具定义组装而成

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L1: # OpenCode 源码中文详解（`packages/opencode/src`）
> L3: 逐目录讲解开源终端 AI 编程助手 OpenCode 的 `src` 源码：会话、工具、Provider、Agent、权限、MCP、ACP、LSP 等模块各有一份中文 README，适合想读懂或二次开发 AI coding agen
> L5: > **English summary:** A Chinese walkthrough of the OpenCode source code (`packages/opencode/src`). Each of the 36 m

## 星数曲线

```mermaid
xychart-beta
    title "Ubik42/OpencodeSrcChineseDoc 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-10 26 → 2026-12-12 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `ffc68d9c435b` · [字段定义](../../DATASET.md)*
