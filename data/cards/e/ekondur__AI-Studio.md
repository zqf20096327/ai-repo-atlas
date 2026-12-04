# ekondur/AI-Studio

⭐ 52 · C# · MIT · 推送 2026-11-03 · [GitHub](https://github.com/ekondur/AI-Studio) · [官网](https://marketplace.visualstudio.com/items?itemName=ekondur.AI-Studio) · 个人维护

**给 VS2022 开发者的右键 AI 编码助手扩展**

Visual Studio 2022/2026 的 VSIX 扩展，通过右键上下文菜单在 IDE 内提供代码生成、重构、注释与 XML 文档、单元测试生成、解释、安全审查与性能分析命令。支持 OpenAI、Azure AI、Anthropic 与 Ollama（本地或云）四种提供商，可在选项页切换；自研的有界源码收集器为 C# 项目收集依赖与调用方上下文，配合预算上限（声明数、字符数、时限）。响应先在 Chat 窗口展示，编辑操作经 diff 预览后由用户手动应用。要求 VS 2022 17.10+ 与 Roslyn 4.10+ 工作区。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 右键触发代码生成/重构/注释/测试/安全/性能 8 类命令
- 支持 OpenAI、Azure AI、Anthropic、Ollama（本地或云）四种提供商
- C# 项目内有界源码收集：依赖与调用方上下文带预算上限
- 响应经 Chat 预览与 diff，由用户确认后才应用

## 适用场景

- 在 Visual Studio 里右键为选中代码补全实现或生成单元测试
- 对选中的 C# 代码做安全与性能的 AI 辅助静态审查
- 通过本地 Ollama 在内网环境使用 AI 编码命令

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: AI Studio is a Visual Studio 2022, 2026 extension that adds AI-assisted code generation, refactoring, documentation,
> L17: - Supports **OpenAI**, **Azure AI**, **Anthropic (Claude)**, and **Ollama** (local or cloud) — switch provider from

## 星数曲线

```mermaid
xychart-beta
    title "ekondur/AI-Studio 星数(近 3 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-12-04"]
    y-axis "stars" 50 --> 53
    line [51, 52, 52]
```

2026-11-01 51 → 2026-12-04 52（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6e47a3d6e4af` · [字段定义](../../DATASET.md)*
