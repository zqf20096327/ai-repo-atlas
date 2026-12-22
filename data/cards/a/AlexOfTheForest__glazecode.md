# AlexOfTheForest/glazecode

⭐ 5 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/AlexOfTheForest/glazecode) · [官网](https://alexoftheforest.github.io/glazecode/) · 个人维护

**自带模型的免费开源 AI 代码编辑器，跨三大平台**

基于 VSCodium 分支改造的桌面代码编辑器，内置 AI 功能：聊天、Agent/Ask/Team 模式、行内 AI 编辑、补全、网页描述生成与实时预览、GitHub 发布推送、流量日志记录每次请求与响应。唯一使用模式是自带模型（BYOK）：可连 Ollama/LM Studio/llama.cpp/vLLM 等本地运行时，或填各家 API key，亦可走 ChatGPT 与 GitHub Copilot 登录。提供 Windows exe/portable、macOS dmg、Linux deb/tar.gz 安装包，附带 SHA-256 校验与 GitHub 构建证明。维护者为个人学生，无公司团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自带模型为唯一模式：本地 Ollama 一键安装接线，或任意 OpenAI/Anthropic 兼容 API
- AI 流量日志公开每次请求的 URL、头部、完整 prompt 与响应，本地留档 requests.jsonl
- Agent/Ask/Team 三模式，Team 由规划者、构建者、审阅者分工且各选模型
- 内置 GitHub 集成与扩展系统，AI 代码零依赖纯 JavaScript 约 6000 行

## 适用场景

- 不想要订阅和账号，用本地模型做 AI 辅助编码
- 描述页面让 Agent 逐段生成网站并实时预览
- 审查 AI 编辑器到底发送了什么内容
- 多个 AI 分工协作完成项目构建与审阅

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6:  A free, open-source AI code editor for Windows, macOS and Linux that runs on your own models:
> L38: |**Your model, always free**|Bring-your-own-model is the *only* mode. No account, no subscription, no "Pro" tier.|
> L109: |**Agent, Ask, Team**|mode menu|**Agent** builds and edits files, **Ask** only answers, **Team** lets several AIs 

## 星数曲线

```mermaid
xychart-beta
    title "AlexOfTheForest/glazecode 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-22"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-16 5 → 2026-12-22 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `6b497b5ad8d5` · [字段定义](../../DATASET.md)*
