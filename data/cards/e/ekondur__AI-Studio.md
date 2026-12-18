# ekondur/AI-Studio

⭐ 52 · C# · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ekondur/AI-Studio) · [官网](https://marketplace.visualstudio.com/items?itemName=ekondur.AI-Studio) · 个人维护

**Visual Studio 右键 AI 编码扩展：生成/重构/测试/审查**

面向 Visual Studio 2022/2026 用户的 VSIX 扩展，通过右键菜单在 IDE 内调用大模型完成代码生成、注释与 XML 文档生成、重构、代码解释、安全检查、性能分析与单元测试生成。支持 OpenAI、Azure AI、Anthropic 与 Ollama（本地或云）四种提供方，可在选项页切换；所有响应先在 Chat 窗口展示，经 diff 预览后手动应用。C# 场景使用 Roslyn 工作区 API 做依赖与调用方分析，分析范围有明确的预算上限。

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

- 右键菜单触发 8 类命令：Code It、Refactor、Explain、Security Check、Add Unit Tests 等
- 支持 OpenAI/Azure AI/Anthropic/Ollama 四提供方及任意 OpenAI 兼容端点
- 响应先入 Chat 窗口，经 diff 预览手动 Apply，不自动改文件
- C# 安全检查与性能分析基于 Roslyn 收集依赖源码与调用方，带预算上限

## 适用场景

- 写代码时右键生成方法实现或单元测试
- 为公开 API 批量补 XML 文档注释
- 提交前对涉及加密/用户数据的代码做 AI 辅助安全审查
- 本地 Ollama 模型离线辅助编码

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: AI Studio is a Visual Studio 2022, 2026 extension that adds AI-assisted code generation, refactoring, documentation,
> L17: - Supports **OpenAI**, **Azure AI**, **Anthropic (Claude)**, and **Ollama** (local or cloud) — switch provider from

## 星数曲线

```mermaid
xychart-beta
    title "ekondur/AI-Studio 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-11-19 52 → 2026-12-18 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `899813345716` · [字段定义](../../DATASET.md)*
