# jenkinsci/explain-error-plugin

⭐ 46 · Java · MIT · 推送 2026-12-09 · [GitHub](https://github.com/jenkinsci/explain-error-plugin) · [官网](https://plugins.jenkins.io/explain-error/) · 组织维护

**Jenkins 插件：用 AI 向开发者解释构建失败原因**

以 Jenkins 插件形式，将失败的构建日志（默认读取最多 200 行失败步骤日志）发给用户配置的 AI 提供商，生成包含根因、修复步骤与相关日志行的解释，显示在构建页、Stages 页或通过 explainError() Pipeline 步骤返回文本/字段。支持十二家 AI 提供商、发送前掩码日志中的密钥、文件夹级配置、请求配额与用量统计、自动解释失败构建（每小时与并发上限），以及实验性的 AI 自动修复（开 PR 供人工审查）。要求 Jenkins 2.528.3+ 和可访问的 AI 提供商。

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

- 支持十二家 AI 提供商，含 Ollama、LiteLLM 等私有端点与自托管模型
- 发送前掩码日志中的 tokens/keys/passwords，可自定义模式并预览发送内容
- explainError() Pipeline 步骤可返回结构化字段用于通知与路由
- 实验性 AI auto-fix：向 GitHub/GitLab/Bitbucket 开修复 PR，仅开不合并

## 适用场景

- 失败构建后一键获取根因解释，不必翻长控制台日志
- Pipeline 中在 failure 阶段自动生成解释并接入通知路由
- 团队按文件夹配置各自的提供商、语言与提示指令
- 通过 REST API 获取解释字段做二次集成

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: Explain Error turns a failed Jenkins build into a short explanation: what broke, why, and how to fix it. It reads th
> L22: - **Twelve AI providers**: Anthropic (Claude), AWS Bedrock, Azure OpenAI, Custom Okta AI, DeepSeek, Google Gemini,
> L33: Requirements: Jenkins 2.528.3 or newer, and an AI provider you can reach from the controller.

## 星数曲线

```mermaid
xychart-beta
    title "jenkinsci/explain-error-plugin 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-11-12 46 → 2026-12-11 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6e9cc1d80273` · [字段定义](../../DATASET.md)*
