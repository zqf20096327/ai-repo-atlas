# alex-cova/Penumbra

⭐ 17 · C · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/alex-cova/Penumbra) · [官网](https://umbraeditor.com) · 个人维护

**Mac 原生代码编辑器 Umbra 与底层文本引擎库 Penumbra**

仓库包含两部分：Umbra 是 macOS 原生代码编辑器，提供 Metal 渲染、mmap 大文件支持、多光标、项目资源管理、git 工作流、Java/Gradle 支持（JDI 调试器）与集成终端；内置基于 AgentKit 的编码 agent，可读写文件、执行 shell 命令，支持 Meta Muse、OpenAI 兼容 API、Ollama 本地模型及 MLX/Apple Intelligence 端侧模型。Penumbra 是其下的 AppKit 文本引擎与编辑器智能库，可经 SwiftPM 嵌入第三方应用。构建需 macOS 26 与 Xcode 26+，库以 Apache-2.0 许可发布。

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

- Metal 渲染、piece-tree 大文件存储与多光标编辑的原生文本引擎
- 内置编码 agent：文件读写、shell 执行（带审批）、checkpoint 回滚与 /compact
- 模型接入支持 Meta Muse、OpenAI 兼容 API、localhost Ollama 与 MLX 端侧模型
- Penumbra 库可经 Swift Package Manager 嵌入自建 macOS 编辑界面

## 适用场景

- 在 Mac 上进行 Java/Swift/TypeScript 项目的日常编辑与调试
- 在编辑器内通过对话 agent 探索并修改代码库
- 为自己的 macOS 应用嵌入代码编辑与智能补全能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Umbra** is a fast macOS code editor with a built-in coding agent. **Penumbra** is the AppKit text engine and IDE-i
> L40: Dock the chat beside the editor or expand it full-width. The agent is AgentKit, wired to your real workspace, inclu

## 星数曲线

```mermaid
xychart-beta
    title "alex-cova/Penumbra 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-16", "2026-12-22", "2026-12-25"]
    y-axis "stars" 9 --> 18
    line [10, 12, 14, 15, 16, 17, 17]
```

2026-11-29 10 → 2026-12-25 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7c2afeacf654` · [字段定义](../../DATASET.md)*
