# hamedghaderi/review

⭐ 14 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/hamedghaderi/review) · [官网](https://review-code.dev/) · 个人维护

**本地桌面 Git 分支与 PR 代码审查工具，可选 AI 审查**

基于 Electron 的桌面应用，用于本地审查 Git 分支与 GitHub 拉取请求：逐行评论、确认后才发布到 GitHub 待审列表，评论保留在本地。可选的 AI 审查器会读取仓库上下文（调用方、同表写入代码、关联 PR）、用第二个模型自检发现、记录用户否决决策，并通过只读 MCP 服务器让编码 agent 读取审查结果。提供 macOS/Windows/Linux 安装包与 Homebrew 安装，源码构建需 Node 22.12+ 与 Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 审查固定到具体 commit，基于 merge base 比较 diff
- AI 审查读取仓库上下文并自检发现，可调用用户 MCP 服务器
- 支持 OpenAI、Anthropic、Gemini、OpenRouter、OpenAI 兼容端点及 Ollama/LM Studio 本地模型
- 只读 MCP 服务器向编码 agent 暴露审查发现

## 适用场景

- 在本地逐行审查分支与 PR，确认后再统一发布
- 为代码变更引入可自检、会记忆否决偏好的 AI 审查器
- 让编码 agent 通过 MCP 读取审查发现

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  Code review on your own machine.
> L31: ### The AI reviewer
> L33: Optional, and off until you use it. Sending a diff to a model is the easy part; this is what Review does around it.

## 星数曲线

```mermaid
xychart-beta
    title "hamedghaderi/review 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-28", "2026-12-30"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-01 12 → 2026-12-30 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `baf4be976392` · [字段定义](../../DATASET.md)*
