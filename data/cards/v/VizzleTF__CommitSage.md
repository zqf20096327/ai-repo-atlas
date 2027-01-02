# VizzleTF/CommitSage

⭐ 56 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/VizzleTF/CommitSage) · [官网](https://marketplace.visualstudio.com/items?itemName=VizzleTF.geminicommit) · 个人维护

**VSCode 扩展：用所选 AI 服务自动生成 Git 提交消息**

一个 VS Code 扩展，读取用户暂存的代码变更，调用用户自选的 AI 服务生成提交消息并写入 Source Control 输入框。支持 12 种服务接入、11 种提交格式、10 种消息语言、commitlint 校验自动修复重试，可把混合变更拆分为多个逻辑提交。API key 存于 VS Code SecretStorage，diff 中的已知密钥格式被掩码；使用免费档服务时数据可能被用于训练，README 提示可改用本地服务。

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

- 12 种服务接入：Gemini、OpenRouter、Groq、Anthropic、OpenAI、DeepSeek、xAI、Codestral、Mistral、Ollama、Claude Code、Custom
- 11 种提交格式与 10 种消息语言（含中文）
- Split Changes into Commits：将混合变更按文件分组为多个逻辑提交
- 敏感文件不外传、diff 中已知密钥格式模式掩码

## 适用场景

- 生成符合 conventional 等规范格式的提交消息
- 把混在一起的改动拆成多个语义清晰的提交
- 接入本地 Ollama 以避免代码 diff 发往云端

## 场景标签

 · 领域:开发者工具/Git

## 证据(README 行号)

> L7: Commit Sage is a VS Code extension that writes Git commit messages from your changes with an AI provider of your cho
> L37: - 12 providers: Gemini, OpenRouter, Groq, Anthropic, OpenAI, DeepSeek, xAI, Codestral, Mistral, Ollama, Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "VizzleTF/CommitSage 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 52 --> 57
    line [53, 56, 56]
```

2026-12-04 53 → 2027-01-02 56（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `569c6c63dc0e` · [字段定义](../../DATASET.md)*
