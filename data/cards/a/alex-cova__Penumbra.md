# alex-cova/Penumbra

⭐ 17 · C · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/alex-cova/Penumbra) · [官网](https://umbraeditor.com) · 个人维护

**Mac 原生代码编辑器（Umbra）与可嵌入文本引擎库（Penumbra），内置编码 agent**

仓库包含两部分：Umbra 是基于 Metal 渲染的 macOS 原生代码编辑器，带完整编码 agent harness、项目浏览器、git 工作流、集成终端、调试工具窗口，专门支持 Java/Gradle（补全、检查、JDI 调试、覆盖率、类图）与 SwiftUI 实时预览；Penumbra 是其底层的 AppKit 文本引擎与编辑器智能库，提供 piece-tree 大文件存储、tree-sitter 高亮、补全/导航/LSP 钩子，可通过 SwiftPM 嵌入到第三方应用。Umbra 以 zip 发布，要求 Apple silicon 与 macOS 26+；从源码构建需 Xcode 27+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Metal 渲染、mmap 支持大文件、多光标与列选择的编辑引擎
- 内置 AgentKit 编码 agent：文件读写、shell 执行（需批准）、计划/自动权限模式、检查点回退
- Java/Gradle 支持：同步、补全、检查、JDI 调试器、覆盖率与性能分析、类与依赖图
- Penumbra 以 SwiftPM 库形式提供，App Store 沙盒兼容的 API 设计

## 适用场景

- 在 Mac 上用原生编辑器做 Java/Gradle 与 Swift 开发
- 在编辑器旁停靠编码 agent，对真实工作区执行代码修改
- 为自己的 macOS 应用嵌入高性能文本编辑与补全能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Umbra** is a fast macOS code editor with a built-in coding agent. **Penumbra** is the AppKit text engine and IDE-i
> L13: A **Sublime Text–style** editor that stays light, opens real project folders, and ships a **full coding-agent harne
> L34: Dock the chat beside the editor or expand it full-width. The agent is AgentKit, wired to your real workspace, inclu

## 星数曲线

```mermaid
xychart-beta
    title "alex-cova/Penumbra 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-16", "2026-12-22", "2026-12-27"]
    y-axis "stars" 9 --> 18
    line [10, 12, 14, 15, 16, 17, 17]
```

2026-11-29 10 → 2026-12-27 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6010ffbdf550` · [字段定义](../../DATASET.md)*
