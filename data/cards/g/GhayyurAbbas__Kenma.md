# GhayyurAbbas/Kenma

⭐ 3 · C# · MIT · 推送 2026-12-18 · [GitHub](https://github.com/GhayyurAbbas/Kenma) · [官网](https://github.com/GhayyurAbbas/Kenma/releases/latest) · 个人维护

**Windows 托盘应用：把粗糙提示词改写成结构化提示词**

面向 Windows 用户的提示词增强托盘工具：粘贴模糊的原始 prompt 后，通过内置的工程化 system prompt 重写为含任务、上下文、约束与输出格式的结构化提示词，缺失信息以 [PLACEHOLDER] 标记而非编造。支持多引擎接入（Anthropic/OpenAI/Gemini/OpenRouter/Claude Code/Ollama/LM Studio/离线模板）与 Auto 自动回退；本地输入时提供实时清晰度评分预检，历史记录存于本地。x64/ARM64 安装包分发，无安装器；源码构建需 .NET 10 SDK；不支持 macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置提示词工程 system prompt，缺失处标记占位符而非编造
- 多引擎接入与 Auto 模式自动回退，结果标注所用引擎
- 本地输入实时清晰度评分，标记缺失的上下文/格式/受众/约束
- 离线模板与本地模型（Ollama/LM Studio）可用，API 密钥存于 Windows Credential Manager

## 适用场景

- 在发给 ChatGPT、Claude、Cursor 等工具前先把粗糙需求整理成结构化提示词
- 无 API key 时用本地模型或离线模板做提示词结构化
- 为编码 Agent 编写带作用域与先调查后改码步骤的提示词

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: A tiny Windows tray app that turns rough prompts into clear, well-structured ones, like having a professional prompt
> L30: |**Prompt engineering built in**|A tuned system prompt that adds structure without inventing facts. Coding prompts 

## 星数曲线

```mermaid
xychart-beta
    title "GhayyurAbbas/Kenma 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `8188360d5f40` · [字段定义](../../DATASET.md)*
