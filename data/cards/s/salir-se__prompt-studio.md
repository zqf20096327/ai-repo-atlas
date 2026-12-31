# salir-se/prompt-studio

⭐ 6 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/salir-se/prompt-studio) · 个人维护

**面向 AI agent 的可视化提示词构建与验证工作台**

本地的提示词工程工具：用户的编码 agent（Claude Code、Codex 或任意 MCP 客户端）通过内置 MCP 服务器编辑提示词，编辑器在浏览器中实时展示段落图谱、变量、输入/输出契约与检查项。支持按所选 provider 运行提示词、保存确定性测试套件、按 Git 标签对比版本、可选 LLM judge，每次保存生成 Git 提交并可发布分支和 PR。API key 仅存于本地服务器内存。提供桌面二进制、npm 包（Bun 1.4.4+）与 Docker 三种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 经 MCP 编辑提示词，浏览器实时呈现结构图谱与变量
- 自动检查与可选 AI review 检测占位符错误与契约违规
- 测试套件评估与 Git 标签版本对比，附可选 LLM judge
- 本地运行，每次保存即 Git 提交，支持发布 PR

## 适用场景

- 让编码 agent 起草提示词，人工在图谱视图中审阅与调整
- 为支持分诊类提示词建立回归测试套件并对比版本
- 团队通过 GitHub 分支与 PR 协作评审提示词变更

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: **See what your AI agent is doing to your prompts.** Prompt Studio is a visual prompt builder for AI-assisted
> L107: - **Run prompts.** Choose a provider (Anthropic, OpenAI, OpenRouter, Z.ai, or any OpenAI-compatible endpoint),
> L110: - **Evaluate.** Save test suites with deterministic output checks, compare two versions (Git tags or the current

## 星数曲线

```mermaid
xychart-beta
    title "salir-se/prompt-studio 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-03 4 → 2026-12-31 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `7a3dff319e33` · [字段定义](../../DATASET.md)*
