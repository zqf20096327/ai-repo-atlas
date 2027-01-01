# ragnarok22/gsmart

⭐ 15 · TypeScript · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/ragnarok22/gsmart) · [官网](https://ragnarok22.github.io/gsmart/) · 个人维护

**面向 Git 开发者：把 diff 生成 Conventional Commit 提交信息**

终端工具：读取 Git 暂存 diff，调用所选 AI 提供商生成 Conventional Commit 格式的提交信息，用户可在终端内审阅、编辑、多轮反馈、恢复历史候选或直接提交。支持 OpenAI、Anthropic、Gemini、Mistral、Fireworks 等 6 个托管提供商，也可通过 OpenAI 兼容接口接 Ollama、LM Studio 等本地模型。通过 .gsmartrc.json 在仓库共享类型、scope 与写作规范，自动导入兼容的 commitlint 规则。需要 Node.js 22.12.0+ 与 Git 2.25+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个托管提供商 + ChatGPT 订阅登录 + OpenAI 兼容本地端点（Ollama/LM Studio）
- 审阅流程：编辑、多轮反馈、恢复早期候选，保留最终决定权
- .gsmartrc.json 团队规范共享与 commitlint 兼容规则自动导入
- 提交拆分计划建议（plan）、机器可读输出（--output message/json）支持脚本与 Git hooks

## 适用场景

- 在终端为暂存变更生成符合 Conventional Commits 的提交信息
- 把混杂的改动拆分成多个有条理的提交
- 团队统一提交信息类型、scope 与语言规范

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: GSmart turns your Git diff into an AI-generated Conventional Commit. Review the suggestion, edit it, refine it with 
> L18: - **Choose your AI.** Use six hosted providers, ChatGPT subscription login, or local models through Ollama and LM S

## 星数曲线

```mermaid
xychart-beta
    title "ragnarok22/gsmart 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7c181bfb863f` · [字段定义](../../DATASET.md)*
