# officecli/officedex

⭐ 997 · TypeScript · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/officecli/officedex) · [官网](https://officedex.ai/) · 组织维护 · 中文 README

**开源 AI 桌面工作区：用自然语言创建和编辑 Word/Excel/PPT 文件**

基于 Electron 的本地优先桌面应用，面向 macOS 与 Windows 用户，可直接以 OOXML 格式生成和编辑 .docx/.pptx/.xlsx 文件，无需安装 Microsoft Office。核心机制：内置多标签编辑器支持选区感知的 AI 操作（Dex），可对选中句子、幻灯片或单元格区域就地改写、重构或分析；用户自带 LLM API key（OpenAI/Anthropic/Azure 或 OpenAI 兼容本地服务器），文档处理默认在本地进行。文档生成引擎为闭源的 OfficeCLI 命令行二进制，随安装包捆绑分发，GPL-3.0 许可仅覆盖桌面工作区本身。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接操作 OOXML 原生格式生成与编辑 .docx/.pptx/.xlsx，无需 Microsoft Office
- 选区感知 AI：高亮句子/幻灯片/单元格区域后就地改写或分析，支持一键撤销
- 自带 API key 接入 OpenAI、Anthropic、Azure 或 Ollama/vLLM 等本地兼容服务器
- 多标签内置编辑器与流式任务进度、中途澄清问答

## 适用场景

- 用自然语言生成 Word 报告、Excel 公式分析或 PPT 幻灯片
- 高亮选中文档片段让 AI 就地修订而不影响其余内容
- 在本地环境中编辑 Office 文件而不安装 Microsoft Office

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L11: OfficeDex is the GPL-3.0 open-source desktop workspace powered by the OfficeCLI command-line engine. It brings nati
> L15: - **Selection-aware AI (Dex)** — Highlight a sentence, slide, or cell range and ask Dex to rewrite, restructure, or
> L17: - **Flexible model setup** — Bring your own LLM API key (OpenAI, Anthropic, Azure, or OpenAI-compatible servers suc

## 星数曲线

```mermaid
xychart-beta
    title "officecli/officedex 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 990 --> 1074
    line [1059, 1060, 1061, 1062, 1063, 1062, 1063, 1065, 1066, 1067, 997, 997]
```

2026-11-18 1,059 → 2026-12-17 997（-62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a7b5c137f620` · [字段定义](../../DATASET.md)*
