# ekondur/AI-Studio

⭐ 52 · C# · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ekondur/AI-Studio) · [官网](https://marketplace.visualstudio.com/items?itemName=ekondur.AI-Studio) · 个人维护

**Visual Studio 扩展：右键调用 AI 做代码生成/重构/审查**

以 VSIX 形式集成到 Visual Studio 2022/2026 的扩展，通过编辑器右键菜单提供代码生成、重构、注释与 XML 文档、单元测试生成、安全审查、性能分析、Git 提交信息与 PR 描述生成、构建错误解释与修复等命令。所有响应先显示在 Chat 窗口，经 diff 预览后手动应用；支持 OpenAI、Azure AI、Anthropic、Ollama 四个 provider，本地 Ollama 无需 API key。发送前可开启请求预览，并自动将检测到的密钥替换为 [REDACTED]。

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

- 右键菜单触发 14+ 种编码与 Git 命令，响应统一在 Chat 窗口展示并可 diff 后应用
- 支持 OpenAI、Azure AI、Anthropic、Ollama 四个 provider，可切换任意 OpenAI 兼容端点
- 发送前自动遮蔽检测到的密钥（API key、token、连接字符串、私钥块）
- 会话历史保留最多 20 次对话，可导出为 Markdown

## 适用场景

- 在 Visual Studio 内右键对选中代码做重构和生成单元测试
- 本地 Ollama 离线环境下做 AI 辅助编码
- 发送前预览请求并遮蔽代码中的敏感凭据
- 从 Git diff 生成 Conventional Commit 与 PR 描述

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: AI Studio is a Visual Studio 2022, 2026 extension that adds AI-assisted code generation, refactoring, documentation,
> L17: - Supports **OpenAI**, **Azure AI**, **Anthropic (Claude)**, and **Ollama** (local or cloud) — switch provider from
> L59: AI Studio supports four providers out of the box. Switch between them at any time under `Tools > Options > AI Studi

## 星数曲线

```mermaid
xychart-beta
    title "ekondur/AI-Studio 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-11-30 52 → 2026-12-29 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `48d513732b93` · [字段定义](../../DATASET.md)*
