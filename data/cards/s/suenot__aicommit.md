# suenot/aicommit

⭐ 25 · Rust · Unlicense · 推送 2026-12-16 · [GitHub](https://github.com/suenot/aicommit) · [官网](https://aicommit.suenot.com) · 个人维护

**给开发者的 CLI 工具：用 LLM 生成 git 提交信息**

面向使用 git 的开发者的命令行工具，读取变更并调用 LLM 生成提交信息，随后自动提交（--add）、推送（--push/--push-all）。支持多 provider（OpenRouter 云端、Ollama 本地、OpenAI 兼容端点）配置与切换；Simple Free 模式自动查询 OpenRouter 免费模型并按 jail/blacklist 三级状态机制做故障切换。还提供 dry-run 预览、交互式多消息选择、逐文件/逐功能拆分提交、版本号管理与 GitHub 发版，以及 VS Code 扩展。提交信息生成依赖所配置 provider 的可用性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Unlicense |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 调用 LLM 从变更生成提交信息，支持 --add/--push/--push-all 自动提交推送
- Simple Free 模式自动选用 OpenRouter 免费模型，含三级状态与故障切换机制
- 支持 OpenRouter/Ollama/OpenAI 兼容端点多 provider 管理与运行时切换
- 提供 VS Code 扩展、prepare-commit-msg hook 与版本号批量管理

## 适用场景

- 日常开发中自动生成符合 commitlint 规则的提交信息
- 用 OpenRouter 免费模型零成本生成提交信息
- 把一批变更拆成多个提交并分别为每个组生成信息
- 在 VS Code 源代码管理视图中一键生成提交信息

## 场景标签

 · 领域:开发者工具/版本控制

## 证据(README 行号)

> L13: A CLI tool that generates concise and descriptive git commit messages using LLMs (Large Language Models).
> L18: - ✅ Uses LLMs to generate meaningful commit messages from your changes
> L22:  - Ollama (local)

## 星数曲线

```mermaid
xychart-beta
    title "suenot/aicommit 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-23 25 → 2026-12-22 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7e30debe7286` · [字段定义](../../DATASET.md)*
