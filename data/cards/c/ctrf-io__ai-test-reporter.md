# ctrf-io/ai-test-reporter

⭐ 61 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ctrf-io/ai-test-reporter) · [官网](https://ctrf.io) · 组织维护

**为测试报告生成 AI 失败摘要的开发者 CLI 工具**

基于 CTRF 开源测试报告标准的 CLI 工具：读取测试框架产出的 CTRF 报告（或经 junit-to-ctrf 转换的 JUnit 报告），将每个失败测试发送给所选 AI 模型，生成失败原因分析与修复建议，摘要嵌入 CTRF JSON 报告中。支持 OpenAI、Anthropic、Azure、Grok、DeepSeek、Mistral、Gemini、OpenRouter 等 300+ 模型及自定义 OpenAI 兼容服务，使用用户自己的 API key。提供多种采样参数、消息条数限制、汇总概览与结构化 JSON 分类分析选项，可与 GitHub Actions、Slack/Teams 等工作流集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对每个失败测试生成 AI 摘要并嵌入 CTRF JSON 报告
- 支持 300+ 模型，含自定义 OpenAI 兼容服务（LocalAI、Ollama 等）
- 结构化 JSON 分析：按代码、超时、应用类问题分类并给出建议
- npx/pnpm dlx 免安装运行，需 Node.js 22.12+

## 适用场景

- CI 流水线中为失败测试自动生成原因分析
- 将 AI 摘要集成到 GitHub Pull Request 或 Slack 通知
- 汇总测试套件失败模式以定位根因
- 无 CTRF reporter 时转换 JUnit 报告后使用

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: AI Test Reporter is a powerful tool that generates intelligent summaries of test results using a wide range of AI mo
> L24: - 🛠️ **Custom Services**: Use your own OpenAI-compatible services (in-house solutions, LocalAI, Ollama, etc.)
> L114: An AI summary for each failed test will be added to your test report.

## 星数曲线

```mermaid
xychart-beta
    title "ctrf-io/ai-test-reporter 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 60 --> 62
    line [61, 61]
```

2026-11-12 61 → 2026-12-11 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `eeb6d6d5338a` · [字段定义](../../DATASET.md)*
